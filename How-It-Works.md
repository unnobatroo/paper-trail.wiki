This page follows one strategy PDF all the way to a reviewed paper trail, and explains *why* each step exists. It's for anyone who wants to understand the machine before trusting its output: reviewers, journalists, new developers. If a word is unfamiliar, it's defined in [[Concepts]].

**What you'll learn:** how the parts of the system fit together; what happens when a strategy is read; how an evidence search works, step by step; and which design choices keep the output honest.

## The parts

```mermaid
flowchart LR
    R(["Reviewer's browser"]) --> APP
    subgraph APP ["One Python process, port 8000"]
        UI["Review workspace<br/>NiceGUI"] -->|"calls in-process"| API["REST API<br/>FastAPI routers"]
    end
    API --> DB[("PostgreSQL + pgvector<br/>records, cache, job queue")]
    W["Job worker<br/>reads PDFs, searches"] --> DB
    W --> M["Model server<br/>LLM, embeddings, reranker"]
    W --> S["Web search<br/>SearXNG or DuckDuckGo"]
    W --> O["Official websites<br/>allowlisted only"]
```

- **The workspace and the API are one app.** The NiceGUI page in your browser doesn't talk to the API over HTTP. It calls the API's own Python functions directly (`ui/actions.py`), so every rule (validation, "unknown candidate" errors, the review-key check) exists in exactly one place.
- **Slow work is a job.** Reading a 150-page PDF with an LLM takes minutes, and so does an evidence search. The API only *queues* that work. In development a thread pool inside the app runs it. In production a separate worker process claims jobs from a queue table in Postgres.
- **The worker can't make decisions.** It logs into the database with a role that is not allowed to accept candidates, accept links or create commitments. Even a bug in the worker can't put something on the record. See [[Database]].

## The pipeline

```mermaid
flowchart TD
    A["Strategy PDF"] --> B["Pages of plain text"]
    B --> C["LLM extraction<br/>JSON answers with a quote"]
    C --> D{"Receipt check<br/>is the quote on the page?"}
    D -- "no" --> X1["dropped"]
    D -- "yes" --> E["Candidates"]
    E --> F{"Human review<br/>a real promise?"}
    F -- "reject" --> X2["Rejected"]
    F -- "confirm" --> G["Commitments"]
    G --> H["Evidence search<br/>official sources of the owner"]
    H --> I["Links<br/>suggested, unreviewed"]
    I --> J{"Human review<br/>does it show it?"}
    J -- "reject" --> X3["Rejected link"]
    J -- "accept" --> K["Trail<br/>evidence, status, money, findings"]
    G -. "nothing accepted" .-> L["Gap"]
```

Two human checkpoints, two machine stages. Let's walk through them.

## Stage 1: reading the strategy

An **ingest job** starts when someone picks a PDF in the workspace's *Ingest* dialog.

1. **PDF to pages.** The parser turns each page into text. The default is pypdf (fast, plain text). Docling (`PARSER=docling`) also understands layout and tables and can OCR scanned pages. If Docling fails, pypdf takes over.
2. **Pages to the LLM.** Pages go to the LLM a few at a time (`LLM_WINDOW`, 1 page in production) with a prompt that says, roughly: *return only JSON; for each commitment give its type, a short title (keep any printed code exactly), one or two sentences, the page number, and a short verbatim quote*. Several calls run at once (`LLM_CONCURRENCY`), so the GPU stays busy.
3. **Structured output.** The request carries a JSON schema with length limits (title 120, text 400, quote 300 characters). The model server is forced to answer in that shape. Small models otherwise paste whole paragraphs, run out of tokens and never close the JSON.
4. **Retries that don't lose pages.** If a multi-page window fails, each page is asked again alone. If a single page's JSON is cut off (dense pages blow the token budget), the page is split into halves and each half is asked, up to two levels deep; a server error on one half skips only that half. The quotes are still checked against the *whole* page.
5. **The receipt check.** For each answer, Paper Trail looks for the quote on the page it names. Whitespace doesn't count, because PDF text often has stray spaces inside words ("bizonyít ékalapú") while the model quotes the clean word. If found, the receipt stored is the **exact span of the raw page text**, not the model's version. If not found, the answer is dropped.
6. **More filters:**
   - *Type:* only objective, measure, target or indicator survive.
   - *Codes:* a leading code like `M1.2` (or a dotted number before a heading, like "1.01 Carbon...") is kept only if the page really prints it. Models like to invent "M1.01" for "1.01". A quantity like "1.5 million trees" is not a code.
   - *Fact-sheet rows:* strategies often have measure fact sheets with rows like "Időtáv: 2021-2030" ("Timeframe") or "Felelős: Jegyző" ("Responsible: the notary"). A quote that starts with one of the profile's `form_labels` (matched as whole words), or is mostly labels and numbers, is a form row, not a promise, and is dropped.
   - *Duplicates:* two answers on the same page that quote the same passage are one commitment. Numbers must match, so "200 fa" ("200 trees") and "500 fa" stay two commitments however alike the rest is, and a quote without numbers is never merged into one that carries a quantity.
7. **Candidates.** What's left is stored as candidates in the *To confirm* stage.

> [!NOTE]
> Extraction is LLM-only. Without a configured LLM (`LLM_BASE_URL` and `LLM_MODEL`), an ingest still records the document but finds nothing, and the job says so. The old regex rules only ever matched one city's layout, so they were removed.

**Why receipts?** An LLM can produce a perfectly plausible promise the document never made. Requiring a verbatim quote, and finding it on the page ourselves, turns every candidate into something a reader can verify in ten seconds. It also means a reviewer judges *the source*, not the model's paraphrase.

## Stage 2: a person confirms

A reviewer reads each candidate's quote and clicks Confirm or Reject (see [[Reviewing]]). Confirming creates a **commitment**. The candidate's code, page, deadline and target travel with it. The commitment also gets a suggested **asset owner**, picked from words in its text using the language profile's cues (water utility words, district heating words, city words, national words; otherwise the district). The reviewer can change it.

The review service refuses to confirm a candidate without a verified receipt (the API answers `422`).

**Why a human click?** Because "is this a real promise by this municipality?" is a judgement. Background statistics, EU targets and section headings look like promises to a model. A wrong commitment wastes a search; a wrong *accepted* one corrupts the record.

## Stage 3: the evidence search

For each confirmed commitment, *Find evidence* queues a search job. Here is one search from start to finish:

```mermaid
sequenceDiagram
    actor Rev as Reviewer
    participant UI as Workspace
    participant Q as Job queue (Postgres)
    participant W as Worker
    participant S as Search (SearXNG)
    participant Web as Official sites
    participant M as Model server
    participant DB as Postgres + pgvector

    Rev->>UI: press s (Find evidence)
    UI->>Q: queue find_evidence job
    W->>Q: claim job (lease)
    W->>DB: which sources? registry rows for this owner
    W->>S: site:domain + short query, per domain
    S-->>W: up to 5 URLs per domain
    W->>Web: fetch each new URL once (allowlist checked)
    Web-->>W: page text
    W->>M: embed new passages (once per model)
    W->>DB: store pages + passage vectors
    W->>DB: hybrid match: vectors + keywords, fused
    DB-->>W: top 20 passages
    W->>M: rerank the 20 with a cross-encoder
    W->>W: best passage per document, read it with audit rules
    W->>DB: store up to 5 evidence rows + unreviewed links
    UI->>Q: poll every 2 seconds
    UI-->>Rev: "Search done: 3 possible matches"
```

The steps in words:

1. **Route.** Which sites to search depends on the asset owner. The search covers registry sources with no owner (the municipality's own) plus the sources registered for this commitment's owner. Which domain belongs to which owner is data in the database, not code. The allowlist is every registry host plus `ALLOWED_DOMAINS`.
2. **Discover (optional).** With `SITEMAPS=true`, the sitemaps and feeds of allowed domains are read for more documents.
3. **Search.** One query per allowed domain: `site:<domain>` plus the first ten words of the title and the code. A full sentence finds nothing on a `site:` search. On the owner's own domains, the owner's name is added. Every registry document URL is added too.
4. **Fetch.** Each URL is downloaded once and cached in the `pages` table forever. HTML goes through trafilatura (main text only), PDFs through the parser. Every redirect is re-checked against the allowlist, hosts that resolve to private network addresses are refused, and downloads are capped at 25 MB.
5. **Chunk.** Each page is cut into passages of about 2,400 characters with 400 characters of overlap. Headings and page markers are hard boundaries, and table rows are never split.
6. **Embed.** Each passage gets an embedding, stored in `chunks`. Embeddings are keyed by model, chunk size and text, so a re-run never re-embeds, and switching models never mixes vectors.
7. **Retrieve (hybrid).** Two rankings run in Postgres: *dense* (nearest embeddings, using an HNSW index) and *lexical* (full-text keyword match, with Hungarian lemmas when huSpaCy is on). They're merged with reciprocal rank fusion, which rewards passages that rank well in either list. The top 20 (`RERANK_K`) go on.
8. **Rerank.** A cross-encoder reads the query and each passage *together* and scores how well they match. It's slower than embeddings and much better at telling "about trees" from "about these trees". If the reranker fails, the job keeps the retrieval order and adds a warning.
9. **Dedupe.** The best passage per document wins. The same document at two URLs (same text, or same title and same years) collapses into one.
10. **Read the passage.** The top 5 are examined, **on the matched passage only**, never the whole document (a 100-page report has every cue word somewhere):
    - organisations, places and dates (GLiNER, plus huSpaCy when enabled);
    - money figures and their budget state (exact regular expressions, see [[Accountability-Rules]]);
    - cancellation or amendment wording, maintenance-only wording, procurement ids, parcel numbers;
    - what the passage says about status ("completed", "under way"...);
    - whether it was published before the strategy (`BASELINE_YEAR`), in which case it can only be background.
11. **Suggest.** Each passage becomes an evidence row and a link with an inspectable score:

    ```text
    score = 0.60 × text similarity
          + 0.15 × shared organisations (up to 2)
          + 0.15 × shared places (up to 2)
          + 0.10 × shared years (up to 2)
    ```

    The suggested relationship comes from simple thresholds on that, and is capped at "related, but indirect" when an audit rule raises a warning. Sources a reviewer has already decided on for this commitment are skipped.

## Stage 4: a person judges, the trail forms

Suggested links appear in the *To review* stage. The reviewer sees the source, the passage, the reasons and any warnings, and accepts (choosing the relationship) or rejects. Then the trail is computed from accepted links only:

- **Status** comes from accepted *direct implementation* evidence, minus any whose contract was later amended or cancelled. The furthest stage a source states wins (announced < planned < in preparation < in progress < completed).
- **Money** lists each budget state found, never a sum, and whether spending is proven.
- **Findings** flag money appropriated but not proven spent, spending only reported, unspent appropriations, and cancelled or amended contracts.
- **Gaps** say what's missing: no implementation evidence, no completion evidence, no measurable target, no confirmed budget.

## What keeps it trustworthy

| Design choice | Why |
|---|---|
| Receipts or nothing | every claim traces to a page and quote, or a URL and passage |
| Human review is a wall | only the review service writes decisions, and the worker's database role can't |
| Reviewed rows are final | a re-run never rewrites evidence or links a person already decided on (database triggers) |
| Passage, not document | entities, money, status and audit cues are read from the matched passage only |
| Plain arithmetic for scores | a wrong weight is visible and fixable; there's no hidden learned scorer |
| Fetch once, embed once | re-running a search costs one query embedding, and the record of what was read is stable |
| Durable jobs | jobs are leased with heartbeats; a dead worker's job is retried (up to 5 attempts, with backoff) instead of lost or run twice |

## What we deliberately didn't build

No auto-acceptance. No status inferred from deadlines. No summing of different kinds of money. No LLM-written summaries of evidence. The plain-English notes are labelled reading aids that never decide anything. A wrong rule is visible and fixable; a wrong generated sentence is a confident lie.

## Next

- The audit rules in detail: [[Accountability-Rules]].
- Do it yourself: [[Getting-Started]].
- The models behind stages 1 and 3: [[Models]].
