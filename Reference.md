Look-up page: every endpoint and every setting. The schema is in
[[Database]]; interactive API docs are at `/docs` on a running instance.

## API

Reads and decisions are synchronous. Ingest and evidence search return
`202` with a job; poll `GET /api/jobs/{id}` until `done` or `failed`.
"Key" means the endpoint requires `X-Review-Key` when
`PAPER_TRAIL_REVIEW_KEY` is set (`403` without it).

| Endpoint | Key | What it does |
|---|---|---|
| `GET /healthz` | | liveness |
| `GET /readyz` | | database write check in a rolled-back transaction, `503` on failure |
| `GET /api/meta` | | storage backend, models, search provider, `review_required` |
| `GET /api/documents` | | ingested documents |
| `GET /api/documents/available` | | files in the document directory |
| `POST /api/documents/ingest` | ✓ | job: extract candidates from a document |
| `GET /api/candidates` | | the confirm queue (`?status=`) |
| `POST /api/candidates/{id}/accept` · `/reject` | ✓ | decide one candidate; accept refuses an unverified receipt (`422`) |
| `POST /api/candidates/bulk` | ✓ | decide many |
| `GET /api/commitments` | | confirmed commitments |
| `POST /api/commitments/{id}/find-evidence` | ✓ | job: evidence search |
| `POST /api/commitments/{id}/jurisdiction` | ✓ | set the asset owner |
| `GET /api/links` | | suggested links (`?status=`, `?commitment_id=`, `?lite=1` drops passages and budgets) |
| `GET /api/links/{id}` | | one link with its full evidence |
| `POST /api/links/{id}/decide` · `POST /api/links/bulk` | ✓ | accept or reject, optionally with a relationship |
| `GET /api/trail` | | commitments with accepted evidence, status, budget states, audit findings and gaps |
| `GET /api/jobs` · `GET /api/jobs/{id}` | | active jobs of a kind · one job |
| `POST /api/translate` | | source-language → English for UI strings, disabled in production |

The frontend's TypeScript types are generated from this API's OpenAPI
schema ([[Running]]). CORS is `PAPER_TRAIL_API_ORIGINS`.

## Configuration

Environment variables or a gitignored `.env`. Production values live in
`deploy/zakazserver/.env` and the Compose file.

### Runtime and storage

| Variable | Default | Meaning |
|---|---|---|
| `PAPER_TRAIL_ENV` | `development` | `production` enforces: PostgreSQL, external jobs, a review key of 32+ characters for the API, a local embedding endpoint, no hosted inference |
| `PAPER_TRAIL_DATABASE_URL` | unset | PostgreSQL; unset = SQLite |
| `PAPER_TRAIL_DB` | `data/processed/paper_trail.db` | SQLite file |
| `PAPER_TRAIL_PROCESS_ROLE` | `api` | `api` or `worker` |
| `PAPER_TRAIL_JOB_MODE` | `internal` | `internal` runs jobs in the API process (dev), `external` only enqueues for the worker |
| `PAPER_TRAIL_DOCUMENT_DIR` | `data/source_documents` | where source documents and parsed artifacts live |
| `PAPER_TRAIL_MODEL_CACHE` | `data/models` | downloaded models |
| `PAPER_TRAIL_API_ORIGINS` | `http://localhost:3000` | CORS origins, comma-separated |
| `PAPER_TRAIL_REVIEW_KEY` | unset | shared secret for mutating endpoints; unset = open review |
| `PAPER_TRAIL_DEPLOYMENT` | empty | badge shown in the UI |

### Sources and search

| Variable | Default | Meaning |
|---|---|---|
| `PAPER_TRAIL_SEARCH` | `ddgs` | `searxng`, `ddgs` (DuckDuckGo) or `fixture` (offline replay) |
| `PAPER_TRAIL_SEARXNG_URL` | unset | private SearXNG, required for `searxng` |
| `PAPER_TRAIL_ALLOWED_DOMAINS` | empty | extra evidence domains on top of the registry; prefer registry rows |
| `PAPER_TRAIL_SITEMAPS` | `false` | discover documents from sitemaps and feeds of allowed domains |
| `PAPER_TRAIL_FETCH_WORKERS` | `2` | concurrent fetches (1–8) |
| `PAPER_TRAIL_MAX_DOC_CHARS` | `4000000` | emergency document bound, truncates and warns |
| `PAPER_TRAIL_BASELINE_YEAR` | derived | evidence published earlier can only be background |
| `PAPER_TRAIL_LANGUAGE` | `hu` | language profile for the deterministic rules (`hu`, `en`) |

### Parsing and language

| Variable | Default | Meaning |
|---|---|---|
| `PAPER_TRAIL_PARSER` | `pypdf` | `docling` for layout, tables and OCR (pypdf stays the fallback) |
| `PAPER_TRAIL_PARSER_DEVICE` | `cpu` | `cuda` for GPU Docling |
| `PAPER_TRAIL_NLP` | `rules` | `huspacy` for Hungarian lemmas and passage NER |

### Models

| Variable | Default | Meaning |
|---|---|---|
| `PAPER_TRAIL_EMBED_MODEL` | multilingual MiniLM (local) | `openai:<model>` for an OpenAI-compatible server, `hashing` offline stub, `jina` hosted |
| `PAPER_TRAIL_EMBED_BASE_URL` · `_API_KEY` | unset | endpoint and key for `openai:` embeddings |
| `PAPER_TRAIL_RERANKER` | `auto` | `goethe` (any `/rerank` endpoint), `none`, `jina`, or a local model name; `auto` = Jina when `JINA_API_KEY` is set |
| `PAPER_TRAIL_RERANK_BASE_URL` · `_API_KEY` | unset | endpoint and key for `goethe` |
| `PAPER_TRAIL_RERANK_K` | `20` | passages sent to the reranker |
| `PAPER_TRAIL_RERANK_BATCH` | `2` | passages per rerank request; `20` for a GPU server |
| `PAPER_TRAIL_LLM_BASE_URL` · `_API_KEY` · `_MODEL` | unset | LLM extractor endpoint; unset = rules only |
| `PAPER_TRAIL_LLM_WINDOW` | `4` | pages per LLM call; `1` for small models |
| `PAPER_TRAIL_LLM_CONCURRENCY` | `1` | LLM calls in flight; match the server's max concurrency |
| `PAPER_TRAIL_MODEL_CA_BUNDLE` | unset | CA certificate for model servers only (Goethe's self-signed one) |
| `PAPER_TRAIL_SPARSE` | `false` | optional BGE-M3 sparse vectors on CPU (needs the `sparse` extra) |
| `JINA_API_KEY` | unset | hosted Jina reranker/embeddings (development only) |
| `HF_TOKEN` · `PAPER_TRAIL_MT_MODEL` | unset | UI machine translation (development only) |

### Deployment (`deploy/zakazserver/.env`)

`POSTGRES_PASSWORD`, `PAPER_TRAIL_API_DB_PASSWORD`,
`PAPER_TRAIL_WORKER_DB_PASSWORD`, `PAPER_TRAIL_REVIEW_KEY`,
`SEARXNG_SECRET`, `ACME_EMAIL`, `PAPER_TRAIL_DOMAIN`,
`PAPER_TRAIL_BACKUP_DIR`, `HUSPACY_MODEL_URL`, `PAPER_TRAIL_SPARSE`,
`GOETHE_API_KEY`, `GOETHE_CERT`. See [[Deployment]].

## Command-line tools

| Command | What it does |
|---|---|
| `python -m paper_trail.worker` | the job worker |
| `python -m paper_trail.maintenance reset · rerun · source` | erase generated output, re-queue, manage the source registry |
| `scripts/ops/migrate_local.py` | import a public record ([[Database]]) |
| `scripts/ops/check_postgres.py` | Postgres integration check |
| `scripts/ops/seed_gazetteer.py` | seed streets from OpenStreetMap |
| `scripts/ops/export_openapi.py` | write the OpenAPI snapshot for type generation |
| `scripts/ml/eval_extraction.py` | extraction evaluation ([[Models]]) |
| `scripts/ml/benchmark_retrieval.py` | retrieval benchmark |
| `scripts/ml/quantize/` | calibration set and AWQ job |
| `deploy/zakazserver/goethe-phase.sh` | switch GPU phases |
| `deploy/zakazserver/backup.sh` · `restore-check.sh` | backups and restore verification |
