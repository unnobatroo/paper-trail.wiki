# Ranking Pipeline

How a confirmed commitment becomes a shortlist of evidence links. This is
the retrieval engine of Paper Trail — deterministic, inspectable, and
frozen by benchmark results, not vibes.

## End-to-end sequence

```mermaid
sequenceDiagram
    actor H as Human reviewer
    participant UI as UI / API
    participant EV as EvidenceService
    participant SRCH as SearchProvider (ddgs)
    participant PS as PageStore
    participant VI as VectorIndex
    participant RR as Reranker
    participant DB as Repository (Postgres/SQLite)

    H->>UI: "Find evidence" for commitment
    UI->>EV: find_evidence(commitment, progress)
    EV->>SRCH: site:jozsefvaros.hu {title words + code}
    SRCH-->>EV: candidate URLs
    Note over EV: + OFFICIAL_DOCS registry URLs<br/>de-dupe, allowlist check
    loop each URL (6 concurrent)
        EV->>PS: get(url)
        alt cached
            PS-->>EV: FetchedPage
        else not cached
            EV->>EV: fetch → trafilatura/pypdf → text
            EV->>PS: put(page)
        end
    end
    loop each fetched page
        EV->>VI: get(page, model, 2400)
        alt vectors cached
            VI-->>EV: (chunk, vector) pairs
        else
            EV->>EV: chunk text (2400 chars)<br/>embed(chunks)
            EV->>VI: put(...)
        end
    end
    EV->>VI: match(query_vec, model, pages, k=20)
    VI-->>EV: top-20 chunks by cosine similarity
    EV->>RR: score(query, top-20 chunks)
    RR-->>EV: cross-encoder scores → reorder
    Note over EV: best chunk per document<br/>+ duplicate detection
    loop top-5 distinct documents
        EV->>DB: evidence + budgets + proposed link<br/>(status: unreviewed)
    end
    EV-->>UI: links
    UI-->>H: proposed links for review
```

## The stages, in order

```mermaid
flowchart TD
    A["Commitment<br/>title + summary + code"] --> B["1. Query<br/>first ~10 title words + doc code"]
    B --> C["2. Search<br/>site:-restricted DDG query<br/>per allowed domain"]
    C --> D["+ official registry URLs<br/>(PDFs search engines miss)"]
    D --> E["3. Fetch<br/>allowlist only · HTML→trafilatura<br/>PDF→pypdf · cached forever"]
    E --> F["4. Chunk<br/>2400 chars, full document<br/>never silently truncated"]
    F --> G["5. Embed<br/>multilingual model<br/>cached per (page, model)"]
    G --> H["6. Retrieve<br/>cosine top-20 across all<br/>this run's chunks"]
    H --> I["7. Rerank<br/>cross-encoder rescores<br/>the 20 candidates"]
    I --> J["8. Deduplicate<br/>one chunk per document<br/>+ same-doc detection"]
    J --> K["9. Extract<br/>entities, money, status<br/>on the matched excerpt only"]
    K --> L["10. Propose links<br/>score + reasons · UNREVIEWED"]
    L --> M(["👤 human decides"])
```

### 1–2. Search

The query is deliberately short: the first ~10 words of the commitment
title plus the document code (e.g. `A1.1.1`). Full sentences return
nothing on site-restricted search. One query per allowed domain:
`site:jozsefvaros.hu …`, `site:rev8.hu …`, `site:budapest.hu …`.

The **official document registry** (`sources/official_docs.py`) adds known
report PDFs that search engines surface poorly — these are fetched and
ranked like any other hit, not trusted by fiat.

### 3. Fetch (cached forever)

Only allowlisted hosts are fetched, ever. HTML goes through trafilatura
(boilerplate removal + metadata), PDFs through pypdf. The extracted text
is stored in the `PageStore` — `pages` table in Postgres, or files under
`data/processed/fetched/` locally — and **never fetched twice**.

### 4–5. Chunk & embed (cached per page+model)

Documents are chunked at **2400 characters** — benchmarked: larger
semantic units retrieve better than sentence windows. There is no
truncation except an emergency 4 M char bound that warns loudly.

Each chunk gets a vector from the configured embedding model (default
`multilingual-e5-large`, 1024-dim). Vectors are cached so a second
"Find evidence" run embeds nothing again — in Supabase they live in the
`chunks` table, locally in JSON files keyed by content hash
`sha256(model | chunk_size | text)`.

### 6. Retrieve — cosine top-20

The query vector (commitment title + summary + code embedded) is compared
against every chunk from this run's pages. With Supabase this happens
inside Postgres: `ORDER BY embedding <=> query LIMIT 20` via pgvector
(`match_chunks` RPC). Locally it's a Python cosine loop — same math, same
result.

### 7. Rerank — cross-encoder

The top-20 chunks are rescored by a cross-encoder (default
`BAAI/bge-reranker-v2-m3`), which reads query and chunk *together* and is
much more accurate than vector similarity alone — but too slow to run on
thousands of chunks, hence the two-stage design. This combination beat
the old windowed baseline ~2.7× on recall@5 (raw numbers in
`experiments/results/`).

### 8. Deduplicate — one candidate per document

From the reranked top-20, keep the best chunk per distinct document:

- same URL → skip
- byte-identical text (same PDF at two URLs) → skip
- near-identical titles (≥80% token overlap) **with the same year** →
  same document at two URLs → skip; *different year = different edition,
  keep both*

### 9. Extract — on the matched excerpt only

Entities (organisations, locations, dates) are pulled from the full page,
but **money and status are judged on the winning excerpt** — a 100-page
report contains every cue phrase and dozens of unrelated figures
somewhere; only what sits next to the match counts.

### 10. Propose — score + reasons

Each link gets a transparent weighted score:

```text
score = 0.60 · semantic_similarity
      + 0.15 · min(shared organisations, 2)/2
      + 0.15 · min(shared locations, 2)/2
      + 0.10 · min(shared years, 2)/2
```

and a **suggested relationship** from explicit rules (`ml/matching.py`):

| Condition | Suggestion |
|---|---|
| sim ≥ 0.72 and a shared org or place | `direct_implementation` |
| a money figure and sim ≥ 0.45 | `budget` |
| sim ≥ 0.60 | `supporting` |
| sim ≥ 0.45 | `related_but_indirect` |
| else | `probably_unrelated` |

Every suggestion ships with human-readable reasons ("names the same
organisation: RÉV8 Zrt.", "same year: 2024") so the reviewer sees *why*,
not just *what*. The link is stored `unreviewed` — accepting it is always
a human act (see [[Data-Layer]] for the review state machine).

## Why this design

- **Bounded work**: ~15–25 pages fetched, ~20 chunks reranked, top-5
  proposed — a reviewable list, not a firehose.
- **Cache-first**: a page is fetched once and embedded once; re-runs cost
  one query embedding.
- **Inspectable**: the score is an arithmetic sum of visible features —
  nothing learned, nothing hidden. A learned relationship classifier was
  benchmarked and deliberately rejected.
