This page describes where Paper Trail keeps its data: the tables, how they
connect, how the schema changes, and the database logins that enforce human
review. It's reference for developers and operators.

## One database for everything

Everything lives in PostgreSQL 16 with the pgvector extension: the public
record, the deployment's configuration data, the cache of fetched pages and
their embeddings, the corpus, and the job queue. There's no second store.
Development and tests use a disposable pgvector container; see
[[Getting-Started]].

The code reaches it through SQLAlchemy Core:

- `repositories/database.py` holds the connection the others build on.
- `repositories/policy.py` handles documents, candidates, and commitments.
- `repositories/evidence.py` handles sources, passages, links, money,
  contracts, saved copies, and the history of changes.
- `repositories/places.py` handles streets and parcels.
- `repositories/index.py` handles pages, passages, and the hybrid search.
- `repositories/corpus.py` handles the corpus.
- `jobs/postgres.py` runs the queue.
- `repositories/mapping.py` is the one place rows become domain models.

## The main tables

The diagram shows how the important tables connect.

```mermaid
erDiagram
    documents ||--o{ candidates : "extracted from"
    candidates ||--o| commitments : "confirmed as"
    commitments ||--o{ commitments : "parent of"
    commitments ||--o{ evidence : "searched for"
    commitments ||--o{ links : "has"
    evidence ||--o{ links : "suggested in"
    evidence ||--o{ budgets : "mentions money"
    evidence ||--o{ artifact_evidence : "names"
    evidence ||--o| source_copies : "saved as"
    implementation_artifacts ||--o{ artifact_evidence : "named by"
    pages ||--o{ chunks : "cut into"
    pages ||--o| corpus_items : "read as"

    documents {
        bigint id PK
        text title
        text publisher
        text url
    }
    candidates {
        bigint id PK
        bigint document_id FK
        text suggested_type
        text normalized_title
        int source_page
        text source_excerpt "the receipt"
        bool excerpt_on_page
        text review_status
    }
    commitments {
        bigint id PK
        bigint candidate_id FK
        bigint parent_id FK
        text kind
        text title
        text asset_owner_jurisdiction
        timestamptz searched_at
        real checkable
    }
    evidence {
        bigint id PK
        bigint commitment_id FK
        text url
        text snippet "the passage"
        text status_hint
        text polarity
        text flags
    }
    links {
        bigint id PK
        bigint commitment_id FK
        bigint evidence_id FK
        float score
        text suggested_relationship
        text relationship
        text review_status
        timestamptz decided_at
    }
    budgets {
        bigint id PK
        bigint evidence_id FK
        text kind "budget state"
        text currency
        text amount_raw
        int fiscal_year
    }
    implementation_artifacts {
        bigint id PK
        text procurement_id
        text status
    }
    artifact_evidence {
        bigint artifact_id FK
        bigint evidence_id FK
    }
    source_copies {
        bigint evidence_id PK, FK
        text url
        timestamptz captured_at
        boolean has_quote
    }
    pages {
        bigint id PK
        text url
        text text
    }
    chunks {
        bigint id PK
        bigint page_id FK
        text embed_model
        vector embedding "1024 dims"
        tsvector lexical "stems"
    }
    corpus_items {
        bigint id PK
        text url
        text host
        text kind
        date listed_on
        text status
        bigint page_id FK
    }
```

The tables fall into three groups. The group says who may change them.

### The public record

The pipeline writes these tables, and people decide on them.

| Table | Contents |
|---|---|
| `documents` | Ingested strategy documents: title, publisher, and official URL. |
| `candidates` | The LLM's proposals, each with its page, verbatim quote (`source_excerpt`), `excerpt_on_page`, and `review_status`. |
| `commitments` | Confirmed candidates, forming a tree through `parent_id`. Each has an `asset_owner_jurisdiction`, `searched_at` (when its evidence search last finished), `checkable` (the judge's probability that it names an action; null when not asked), and `done_at` (when a person marked the promise as done; null when nobody has). |
| `evidence` | Matched passages from official sources: URL, passage, organizations, places, dates, status hint, polarity, flags, procurement IDs, and parcels. One row per commitment and URL. |
| `links` | Suggested commitment-evidence matches: score, features, reasons, and the suggested and final relationship. `review_status` starts as `unreviewed`. `decided_at` is when a person decided; it's empty for decisions made before the column existed. |
| `budgets` | Money quoted in a passage: the raw wording, amount, currency, budget state, and fiscal year. |
| `implementation_artifacts` | Contracts and funded projects keyed by their official ID, with a status that only escalates. |
| `artifact_evidence` | Which passages name which artifact. |
| `source_copies` | Where the Wayback Machine keeps a copy of a confirmed source's page: its dated address, when it was captured, and `has_quote` (whether the confirmed passage is in it). At most one row per evidence row, deleted with it. The API and the worker can read, insert, and update rows. |
| `changes` | The public history: each time a source was confirmed (`evidence_added`), withdrawn (`evidence_withdrawn`), or given another relationship (`relationship_changed`), and each time a promise was marked as done (`marked_done`) or lost that mark (`done_withdrawn`); see below. |
| `notes` | Optional plain-English notes and AI suggestions per candidate or link. Only the owner login writes them (`maintenance notes`), and they never touch the review columns. |

#### The history of changes

`links` keeps only the last decision, so without `changes`, a confirmed source
that's later withdrawn would leave no trace. Each row holds the date, the kind
of change, the relationship before and after, and the reason, if the reviewer
gave one for a correction. It never says who decided.

- It's append-only. The API can read and add rows, the worker can only read
  them, and nobody but the owner can change or delete one.
- It has no foreign keys. A history must outlive the promise or source it's
  about, so each row copies the promise's title and the source's title and
  address. When `maintenance merge-duplicates` merges two promises, their
  history continues under the one that's kept.
- The migration added earlier confirmations only where `decided_at` was known,
  because a made-up date would be a false record. Their relationship is empty:
  the database knows today's, not the one they were confirmed with.
- Entries about the done mark are about the promise, so they name no source. A
  promise can have several commitments, and still gets one entry.
- Sources confirmed as `probably_unrelated` aren't in it. Changing a confirmed
  source to that counts as withdrawing it.

### Deployment data

Operators manage these tables. They're never stored in the repository.

| Table | Contents |
|---|---|
| `official_sources` | The source registry: URLs that are always searched, the allowlisted hosts, `jurisdiction` routing for asset owners' sites, and `progress_report` for the city's own progress reports. |
| `places` | The gazetteer: OpenStreetMap streets, squares, and parks, plus parcel numbers found in documents. `confirmed` stays false until a person checks. |
| `language_profiles` | One JSON document per language code, with word lists, patterns, possible asset owners, and the glossary; see [[Concepts]]. |

### System tables and caches

These tables are safe to rebuild.

| Table | Contents |
|---|---|
| `jobs` | The durable queue: kind, payload, status, progress, result, leases, heartbeats, attempts, and next try time. |
| `pages` | Fetched page text by URL, fetched once. |
| `chunks` | Passage text, its embedding (`vector(1024)`, HNSW index), and its stems (`lexical`, in the language profile's text search configuration, GIN index), keyed per embedding model. A page read again keeps only its newest vectors per model. |
| `corpus_items` | Each official site's documents on their way into the corpus: URL, host, kind, date, and status (`listed`, `indexed`, `failed`, or `skipped`), with attempts and the page each became. |
| `document_ingest_pages` | The pages an extractor finished reading, per document, extractor (model and prefilter), and `content_sha` (the SHA-256 of the PDF). A page is recorded in the same transaction as its candidates, so a retried job resumes where it stopped. A revised PDF at the same URL gets new checkpoints. |
| `document_ingest_misses` | How many runs in a row each page came back unreadable, per extractor configuration and `content_sha`. After 3, ingest skips the page and says so. Request failures don't count, a successful read deletes the row, and `maintenance reset` clears the table. |
| `readiness_probe` | Written and rolled back by `GET /readyz` to prove the API can write. |

## Migrations

The schema is a series of numbered SQL files in `db/sql/`, applied in order by
Alembic (`db/alembic.ini`, revisions in `db/alembic/versions/`). Each revision
runs one or more SQL files.

| Revision | SQL | Adds |
|---|---|---|
| `0001_local_baseline` | 001-003, 005-008 | Core tables, pgvector, jobs, the source registry, and "reviewed rows are final" |
| `0002_worker_leases` | 009 | Leases, uniqueness, worker grants, and triggers |
| `0003_accountability` | 010 | Polarity, artifacts, five budget states, jurisdiction, and the gazetteer |
| `0004_language_profiles` | 011 | Language profiles in the database |
| `0005_notes` | 012 | Plain-English notes |
| `0006_reviewed_budgets` | 013 | Workers can't add money to reviewed evidence |
| `0007_ingest_checkpoints` | 014 | `document_ingest_pages`, so a retried ingest resumes |
| `0008_candidate_receipt_key` | 015 | One candidate per document, page, and quoted passage |
| `0009_drop_dead_search_sql` | 016 | Drops SQL functions nothing calls |
| `0010_official_sources_rls_off` | 017 | Row security off on the source registry, so the worker can read it |
| `0011_checkpoint_content_version` | 018 | Checkpoints belong to the PDF bytes they were made from |
| `0012_ingest_page_misses` | 019 | `document_ingest_misses`, the per-page retry cap |
| `0013_commitment_searched_at` | 020 | `commitments.searched_at`, so a search that found nothing counts as done |
| `0014_stemmed_lexical` | 021 | `chunks.lexical` stems in place of huSpaCy lemmas. Empties the `chunks` cache. |
| `0015_corpus_items` | 022 | `corpus_items`, the corpus queue |
| `0016_commitment_checkable` | 023 | `commitments.checkable`, the judge's answer |
| `0017_corpus_items_page_index` | 024 | An index that finds corpus items by page |
| `0018_link_decided_at` | 025 | `links.decided_at`, when a match was confirmed or rejected. Until it runs, saving a match decision fails. |
| `0019_source_copies` | 026 | `source_copies`, the saved copies of confirmed sources. Until it runs, loading matches fails. |
| `0020_changes` | 027 | `changes`, the public history. Until it runs, confirming a source fails. |
| `0021_progress_reports` | 028 | `official_sources.progress_report`, which marks the city's own progress reports. Until it runs, adding a source and reading confirmed sources fail. |
| `0022_promise_done` | 029 | `commitments.done_at`, the mark that a promise is done, and its entries in `changes`. Until it runs, saving a match decision fails. |

To apply them, run:

```sh
DATABASE_URL=postgresql://paper_trail:<password>@<host>/paper_trail \
  uv run alembic -c db/alembic.ini upgrade head
```

Three rules apply to migrations:

- They run with the owner login, never the API or worker login. Alembic reads
  `DATABASE_URL` from the environment only.
- A released SQL file is never edited. A change is a new numbered file and a
  new revision.
- Downgrades are refused. Every `downgrade()` raises an error that says to
  restore a tested backup, because rolling back could weaken the review
  boundaries or discard audit evidence.

## Logins and the review wall

The database has three logins, each with different rights.

| Login | Used by | Can | Can't |
|---|---|---|---|
| Owner (`paper_trail`) | Migrations, `maintenance` commands, scripts | Everything | Is never given to the running services |
| `paper_trail_api` | The API and app process | Read everything, record review decisions, mark promises as done, set jurisdiction; every change passes the review-key check first | Write notes or language profiles, or change or delete the history |
| `paper_trail_worker` | The job worker | Insert documents, candidates, evidence, links, budgets, artifacts, corpus items, saved copies, and unconfirmed places; update caches, saved copies, jobs, and a commitment's `searched_at` and `checkable` | Accept candidates or links, create commitments, mark promises as done, change jurisdiction, confirm places, rewrite reviewed evidence or links, or add money to reviewed evidence |

Three layers enforce the worker's limits, so no single bug can break them:

1. Column-level grants. The worker can insert a candidate but not set its
   `review_status`, and insert a link but not its `review_status` or
   `relationship`. It has no insert right on `commitments`.
2. Triggers. Updating a reviewed link, updating evidence with a reviewed link,
   or adding money to that evidence raises an error. The money trigger takes
   the same per-evidence lock as a review decision, so an insert that races a
   decision waits for it.
3. A startup check. `python -m paper_trail.worker` refuses to run unless it's
   logged in as `paper_trail_worker` with no review rights and
   `PROCESS_ROLE=worker`.

Create the `paper_trail_api` and `paper_trail_worker` roles before you run the
migrations. The migrations grant rights only to roles that exist, so a
development database without them works.

## Check the database layer

Two levels of checks run, both against disposable databases only.

- The test suite (`make test`) needs `TEST_DATABASE_URL` pointing at a
  disposable pgvector server with an owner login. It migrates one template
  database per run and clones a fresh copy for every test; see
  [[Contributing]].
- The integration check exercises the production rules end to end:

  ```sh
  TEST_DATABASE_URL=postgresql://paper_trail:<pw>@localhost:55432/paper_trail \
    uv run python scripts/ops/check_postgres.py
  ```

  It runs the real migrations, then checks role denials, reviewed-row
  protection, idempotent writes, vector replacement and the HNSW plan,
  concurrent job claims, stale lease recovery, lease fencing, timeout retry,
  artifact escalation, gazetteer permissions, and a real `maintenance reset`.

<!-- prettier-ignore -->
> [!WARNING]
> `check_postgres.py` creates test roles with a publicly known password. Never
> point it at a real database.

## Next steps

To update the demo's database, see [[Deployment]]. For every setting and
command, see [[Reference]].
