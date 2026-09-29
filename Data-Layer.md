# Data Layer

Where things live and how they relate. Two storage profiles behind one
set of interfaces: **local** (SQLite + files, for dev/tests) and
**Supabase** (Postgres + pgvector + Storage, for real deployments).

## The domain schema

```mermaid
erDiagram
    documents ||--o{ candidates : produces
    documents {
        bigint id PK
        text title
        text publisher
        text url
    }
    candidates ||--o| commitments : "becomes on accept"
    candidates {
        bigint id PK
        bigint document_id FK
        text suggested_type "objective|measure|target|indicator|background|unclear"
        text text
        text normalized_title
        int source_page "required provenance"
        text source_excerpt "verbatim, required"
        text code "e.g. A1.1.1"
        bool excerpt_on_page "re-verified"
        text responsible_org
        text timeframe
        int deadline_year
        text unit
        float target_value
        text review_status "unreviewed|accepted|rejected"
    }
    commitments ||--o{ commitments : "parent_id hierarchy"
    commitments ||--o{ evidence : "searched for"
    commitments ||--o{ links : "proposed for"
    commitments {
        bigint id PK
        bigint candidate_id FK
        bigint parent_id FK "targets under measures under objectives"
        text kind
        text title
        text summary
        text code
        text responsible_org
        text timeframe
        int deadline_year
        text unit
        float target_value
        int source_page
    }
    evidence ||--o{ links : "ranked in"
    evidence ||--o{ budgets : "yields"
    evidence {
        bigint id PK
        bigint commitment_id FK
        text url
        text title
        text publisher
        date published_on
        text snippet "the winning chunk, verbatim"
        text organisations "JSON array"
        text locations "JSON array"
        text dates_mentioned "JSON array"
        text status_hint "from quoted cue phrases"
        text status_excerpt "the cue, verbatim"
    }
    links {
        bigint id PK
        bigint commitment_id FK
        bigint evidence_id FK
        float score "weighted sum"
        float similarity "cosine component"
        text shared_organisations "JSON array"
        text shared_locations "JSON array"
        text shared_dates "JSON array"
        text suggested_relationship
        text reasons "JSON array, human-readable"
        text relationship "set on review"
        text review_status "unreviewed|accepted|rejected"
    }
    budgets {
        bigint id PK
        bigint evidence_id FK
        text kind "estimated_cost|approved_allocation|reported_expenditure"
        bigint amount_huf
        text amount_raw "verbatim wording"
        int fiscal_year
        text description
        text source_url
    }
```

## The review state machine — nothing self-approves

```mermaid
stateDiagram-v2
    [*] --> unreviewed : pipeline output
    unreviewed --> accepted : 👤 human confirms
    unreviewed --> rejected : 👤 human rejects
    accepted --> rejected : 👤 human reverses
    rejected --> unreviewed : (re-run can re-propose)
    note right of accepted
        Only accepted links enter the trail.
        Commitments exist only for accepted candidates.
    end note
```

`review_status` is written exclusively by `ReviewService` methods —
accept/reject — never by the pipeline itself.

## The system caches (Supabase profile)

Two tables added by `migrations/002_pgvector.sql` replace what used to be
loose files under `data/processed/fetched/`:

```mermaid
erDiagram
    pages ||--o{ chunks : "embedded as"
    pages {
        bigint id PK
        text url UK "fetched once, reused forever"
        text title
        text text "full extracted text, immutable"
        date published_on
        timestamptz fetched_at
    }
    chunks {
        bigint id PK
        bigint page_id FK
        text embed_model "no mixing vector spaces"
        int chunk_index
        text text
        vector embedding "vector(1024), cosine ops"
    }
```

- `pages` — the fetch cache. A URL's extracted text is stored once and
  shared by every later evidence search, across commitments.
- `chunks` — the embedding cache. One row per (page, model, chunk).
  Vectors are right-padded to `vector(1024)` (zero-padding is
  cosine-neutral) so any provider fits.
- `match_chunks(query_embedding, model, match_count, page_urls)` — a SQL
  function doing `ORDER BY embedding <=> query LIMIT k`, i.e. the old
  in-Python "score every chunk, sort, take top-k" executed inside
  Postgres via pgvector. An HNSW index (`vector_cosine_ops`) keeps top-k
  sub-linear as the corpus grows.

## Object storage

```mermaid
flowchart LR
    subgraph Bucket["Supabase Storage — private bucket 'source-documents'"]
        P1["jozsefvaros_klimastrategia_2021.pdf"]
        P2["jkit_beszamolo_2023.pdf"]
    end
    API["API / UI"] -->|read bytes → pypdf| Bucket
    UP["scripts/push_data.py"] -->|upload| Bucket
    DL["scripts/pull_data.py"] -->|download| Bucket
```

Seed PDFs live in the `source-documents` bucket (created by migration
002); the service key reads them server-side. Locally,
`data/source_documents/` remains the fallback for offline dev and tests —
it is gitignored; pull it with `scripts/pull_data.py`.

## Local fallback (SQLite profile)

Same tables in a single `data/processed/paper_trail.db` file (schema in
`infrastructure/database.py`), `fetched/*.txt|.json` for pages,
`fetched/embeddings/*.json` for vectors, `data/source_documents/` for
PDFs. Chosen automatically when `SUPABASE_URL`/`SUPABASE_KEY` are unset —
this is also what the test suite uses.

## Lifecycle / reset

`scripts/reset_demo_state.py` wipes *state* (documents→budgets) but keeps
*caches* (pages/chunks/models) — a fresh demo is fast, nothing is
re-fetched or re-embedded.

## What is *not* in the database — or the repo

Nothing under `data/` is tracked by git. The labelled benchmark is
regenerable via `experiments/build_benchmark.py` and syncs to Storage via
`scripts/push_data.py` / `pull_data.py`.

- `data/benchmark/` — labelled retrieval benchmark; test data, not app
  state.
- `data/models/` — downloaded ONNX weights; a cache, not data.
- `data/source_documents/` — local copies of the bucket's PDFs.
