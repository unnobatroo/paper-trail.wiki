This page describes where Paper Trail keeps its data: the tables, how they connect, how the schema changes over time, and the database logins that enforce human review. It's reference material for developers and operators, with enough explanation that a newcomer can follow why it's built this way.

**What you'll learn:** the three groups of tables, the main relationships (as a diagram), how migrations work, and how the database itself stops the worker from making decisions.

## One database

Everything lives in **PostgreSQL 16 with the pgvector extension**: the public record, the deployment's configuration data, the cache of fetched pages and their embeddings, and the job queue. There's no second store, no file database and no separate vector service. Development and tests use a throwaway pgvector container ([[Getting-Started]]).

The code talks to it through SQLAlchemy Core in `repositories/store.py` (records), `repositories/postgres/index.py` (pages, passages, hybrid search) and `repositories/postgres/jobs.py` (the queue). Rows become domain models in one place, `repositories/mapping.py`.

## The main tables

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
    implementation_artifacts ||--o{ artifact_evidence : "named by"
    pages ||--o{ chunks : "cut into"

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
    }
```

### Public record (written by the pipeline, decided by people)

| Table | What it holds |
|---|---|
| `documents` | ingested strategy documents: title, publisher, official URL |
| `candidates` | the LLM's proposals, each with page, verbatim quote (`source_excerpt`), `excerpt_on_page` and `review_status` |
| `commitments` | confirmed candidates. A tree via `parent_id`; each has an `asset_owner_jurisdiction` |
| `evidence` | matched passages from official sources: URL, passage, organisations, places, dates, status hint, polarity, flags, procurement ids, parcels. One row per commitment and URL |
| `links` | commitment ↔ evidence suggestions: score, the features behind it, reasons, suggested and final relationship. `review_status` starts `unreviewed` |
| `budgets` | money quoted in a passage: raw wording, amount, currency, budget state, fiscal year |
| `implementation_artifacts` | contracts and funded projects keyed by their official id, with a status that only escalates |
| `artifact_evidence` | which passages name which artifact (many to many) |
| `notes` | optional plain-English notes and AI suggestions per candidate or link. Written only by the owner login (`maintenance notes`), and never touches the review columns |

### Deployment data (managed by operators, never in the repository)

| Table | What it holds |
|---|---|
| `official_sources` | the source registry: URLs that are always searched, the allowlisted hosts, and `jurisdiction` routing for asset owners' own sites |
| `places` | the gazetteer: OpenStreetMap streets, squares and parks, plus parcel numbers found in documents (`confirmed` false until a person checks) |
| `language_profiles` | one JSON document per language code: word lists, patterns, glossary ([[Concepts]]) |

### System and caches (safe to rebuild)

| Table | What it holds |
|---|---|
| `jobs` | the durable queue: kind, payload, status, progress, result, leases, heartbeats, attempts, next try time |
| `pages` | fetched page text by URL, fetched once |
| `chunks` | passage text, embedding (`vector(1024)`, HNSW index), lemma text and full-text index, keyed per embedding model |
| `readiness_probe` | written and rolled back by `GET /readyz` to prove the API can still write |

## Migrations

The schema is a series of numbered SQL files in `db/sql/`, applied in order by **Alembic** (`db/alembic.ini`, revisions in `db/alembic/versions/`). Each revision runs one or more SQL files:

| Revision | SQL | Adds |
|---|---|---|
| `0001_local_baseline` | 001-003, 005-008 | core tables, pgvector, jobs, source registry, hybrid search, "reviewed rows are final" |
| `0002_worker_leases` | 009 | leases, uniqueness, worker grants and triggers |
| `0003_accountability` | 010 | polarity, artifacts, five budget states, jurisdiction, gazetteer |
| `0004_language_profiles` | 011 | language profiles in the database |
| `0005_notes` | 012 | plain-English notes |

```sh
DATABASE_URL=postgresql://paper_trail:<password>@<host>/paper_trail \
  uv run alembic -c db/alembic.ini upgrade head
```

Rules:

- Run migrations with the **owner** login, never the API or worker login. Alembic reads `DATABASE_URL` from the environment only.
- Released SQL files are **never edited**. A change is a new numbered file plus a new revision.
- **Downgrades are refused on purpose**. Every `downgrade()` raises an error that says to restore a tested backup instead, because rolling back could weaken the review boundaries or drop audit evidence.

## Logins and the review wall

Three logins, three powers:

| Login | Used by | Can | Cannot |
|---|---|---|---|
| owner (`paper_trail`) | migrations, `maintenance` commands, scripts | everything | (never given to the running services) |
| `paper_trail_api` | the API + workspace process | read everything, record review decisions, set jurisdiction (every change goes through the review-key check first) | write notes or language profiles, which it can only read |
| `paper_trail_worker` | the job worker | insert documents, candidates, evidence, links, budgets, artifacts and unconfirmed places; update caches and jobs | accept candidates or links, create commitments, change jurisdiction, confirm places, rewrite reviewed evidence or links |

How the worker's limits are enforced:

- **Column-level grants.** The worker may insert a candidate, but not its `review_status`; it may insert a link, but not its `review_status` or `relationship`. It has no insert right on `commitments` at all.
- **Triggers.** An update by the worker to a link that's been reviewed, or to evidence with a reviewed link, raises an error.
- **A startup check.** `python -m paper_trail.worker` refuses to start unless it's logged in as `paper_trail_worker` with no review capabilities, and with `PROCESS_ROLE=worker`.

The `paper_trail_api` and `paper_trail_worker` roles are created by `deploy/zakazserver/db/init-roles.sh` when the database volume is first created. The migrations grant their rights only if the roles exist, so a development database without them works fine.

## Checking the database layer

Two levels of checks, both against **throwaway** databases only:

- **The test suite** (`make test`) needs `TEST_DATABASE_URL` pointing at a disposable pgvector server with an owner login. It migrates one template database per run and clones a fresh database from it for every test. See [[Contributing]].
- **The integration check** exercises the production rules end to end:

  ```sh
  TEST_DATABASE_URL=postgresql://paper_trail:<pw>@localhost:55432/paper_trail \
    uv run python scripts/ops/check_postgres.py
  ```

  It runs the real migrations and checks, among other things: role denials, reviewed-row protection, idempotent writes, vector replacement and the HNSW plan, concurrent job claims and dedupe, stale lease recovery, lease fencing, timeout retry, artifact escalation, gazetteer permissions and a real `maintenance reset`.

> [!WARNING]
> `check_postgres.py` creates test roles with a public password. Never point it at a real database.

## Next

- Run the migrations in production: [[Deployment]].
- Every setting and command: [[Reference]].
