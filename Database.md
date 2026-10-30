PostgreSQL 16 with pgvector in production, SQLite for local development
and tests. Both implement the same storage ports
(`repositories/ports.py`); rows are mapped to the domain models in one
place (`repositories/mapping.py`).

## Tables

**Public record** (written by the pipeline, decided by people):

| Table | What it holds |
|---|---|
| `documents` | ingested source documents |
| `candidates` | extracted claims awaiting review, each with page and verbatim excerpt |
| `commitments` | accepted candidates, a parent/child tree, with `asset_owner_jurisdiction` |
| `evidence` | matched passages from official sources, with entities, status hint, polarity, flags, procurement ids and parcels |
| `links` | commitment ↔ evidence suggestions; `review_status` starts `unreviewed` |
| `budgets` | money quoted verbatim, one of the budget states, currency kept |
| `implementation_artifacts` | contracts and funded projects keyed by official id, with escalating status |
| `artifact_evidence` | which passages name which artifact (the m:n graph) |

**Deployment data** (managed by operators, never in the repository):

| Table | What it holds |
|---|---|
| `official_sources` | the source registry: always-searched documents, the fetch allowlist hosts, and `jurisdiction` routing for asset owners |
| `places` | the gazetteer: OSM streets/squares/parks and parcel numbers found in documents (`confirmed` set by a person) |

**System and caches** (safe to rebuild):

| Table | What it holds |
|---|---|
| `jobs` | the durable queue: leases, heartbeats, attempts, backoff |
| `pages` | fetched page text by URL |
| `chunks` | passage embeddings per model, HNSW index, lemma `tsvector` |
| `readiness_probe` | written and rolled back by `/readyz` |

## Migrations

SQL lives in `db/sql/` as numbered files, applied by Alembic
(`db/alembic.ini`, revisions in `db/alembic/versions/`):

```sh
PAPER_TRAIL_DATABASE_URL=postgresql://paper_trail:…@host/paper_trail \
  uv run alembic -c db/alembic.ini upgrade head
```

Run with the owner login, never the API or worker login. Numbered files
are immutable once released: a change is a new file plus a revision.
Downgrades are refused on purpose; restore a tested backup instead.
SQLite applies the same shape at startup (`repositories/sqlite/schema.py`).

## Roles and the review wall

| Login | Can | Cannot |
|---|---|---|
| owner | migrate, maintenance | (not used by services) |
| `paper_trail_api` | read everything, record review decisions, set jurisdiction | (only reachable through the review-key-gated API) |
| `paper_trail_worker` | insert candidates, evidence, links, budgets, artifacts, unconfirmed parcels; update caches and jobs | accept candidates or links, create commitments, change jurisdiction, confirm places, rewrite reviewed evidence or links |

Column-level grants and triggers enforce the worker column; the worker
process also checks its role at startup.

## Integration check

Against an **empty, disposable** database only (it creates test roles with
a public password):

```sh
PAPER_TRAIL_TEST_DATABASE_URL=postgresql://paper_trail:<pw>@localhost:55432/paper_trail \
  uv run python scripts/ops/check_postgres.py
```

It runs the real migrations and checks role denials, reviewed-row
protection, idempotent writes, vector replacement and the HNSW plan,
concurrent job claims and dedupe, stale lease recovery, fencing, timeout
retry, artifact escalation, regression flags and gazetteer permissions.

## Importing data

`scripts/ops/migrate_local.py` moves a public record into an empty,
migrated database. It is a dry run unless `--apply` is given, and writes a
manifest with row counts and checksums (`--manifest`, required).

Sources: `--source-sqlite PATH`, `--source-postgres` (staging database in
`PAPER_TRAIL_SOURCE_DATABASE_URL`) or `--source-export DIR` (one JSONL file
per table). The target is `PAPER_TRAIL_TARGET_DATABASE_URL`.

What it guarantees:

- Original ids, review decisions and sequences are preserved; every
  imported table is re-read and compared by checksum, otherwise the import
  rolls back.
- It refuses a non-empty target and unknown source columns.
- Accepted candidates with unverified receipts block the import for manual
  reconciliation; unaccepted ones need `--quarantine-unverified`, which
  keeps the exact rows in a private file.
- `--merge-duplicate-commitments` folds commitments accepted more than
  once for the same candidate into the lowest id: evidence per URL keeps
  the lowest copy (copies must be identical), a decided link beats an
  unreviewed one, and between decided links the lowest commitment id wins.
  Copies that really differ stop the import.
- Legacy budget kind `approved_allocation` becomes `initial_appropriation`.
- Pages, chunks and jobs are caches and are rebuilt, not copied.

Freeze writes on the source for the final import, and keep the source
documents next to the data backup.
