This is the page to come to when you already know what you're looking for. It lists every setting, command, script, API endpoint and keyboard shortcut in tables, and links out to the explanation pages whenever there's a why behind something. The database schema has its own page, [[Database]], and any running instance also serves interactive API docs at `/docs`.

## Settings

Settings are environment variables, or lines in a gitignored `.env` file in the repository root, and if both set the same thing, the environment variable wins. They're all defined in `src/paper_trail/settings.py`. The production values come from `deploy/zakazserver/docker-compose.yml`, and a dash in the Production column means production just uses the default.

### Runtime

| Variable | Default | Production | What it does |
|---|---|---|---|
| `APP_ENV` | `development` | `production` | `development`, `test` or `production`. Production refuses to start unless `JOB_MODE=external`, the API has a `REVIEW_KEY` of 32+ characters, and embeddings come from an `openai:` model at `EMBED_BASE_URL` |
| `DATABASE_URL` | **required** | per service | PostgreSQL connection string (`postgresql://...`). The only store |
| `PROCESS_ROLE` | `api` | `api` / `worker` | which process this is; the worker refuses to run unless it's `worker` |
| `JOB_MODE` | `internal` | `external` | `internal`: jobs run in a thread pool inside the app (development). `external`: the app only queues jobs in Postgres for the worker |
| `REVIEW_KEY` | empty | a secret (empty for the worker) | shared secret for every change. Empty means open review (fine locally) |
| `DEPLOYMENT` | empty | - | a label beside the name in the workspace's top bar, e.g. the municipality's name |
| `API_ORIGINS` | empty | - | comma-separated CORS origins for *other* clients of the REST API; the workspace is same-origin and doesn't need it |

### Documents and language

| Variable | Default | Production | What it does |
|---|---|---|---|
| `DOCUMENT_DIR` | `data/source_documents` | - | folder the *Ingest* dialog lists PDFs from; Docling writes parsed output to `parsed/` inside it |
| `SOURCE_LANGUAGE` | `hu` | - | code of the language profile to load from the database |
| `BASELINE_YEAR` | guessed | - | strategy year; evidence published earlier can only be background. Unset: the earliest `/YYYY/MM/` in a document URL |
| `PARSER` | `pypdf` | `docling` | PDF reader. `docling` adds layout, tables and OCR on the CPU (needs the `parsing` extra); pypdf stays the fallback |
| `NLP` | `rules` | `huspacy` | `huspacy` adds passage entities (needs the `hungarian` extra and the model wheel). Keyword search always stems with Postgres, in the profile's text config |
| `NER` | `none` | `gliner` | `gliner`: GLiNER finds organisations, places and dates (needs `uv sync --extra ner`, the worker image has it). `none`: only bare years |
| `MAX_DOC_CHARS` | `4000000` | - | emergency size limit per fetched document; longer text is cut and a warning shown |

### Evidence search

| Variable | Default | Production | What it does |
|---|---|---|---|
| `SEARCH_PROVIDER` | `ddgs` | `searxng` | `searxng` (private instance), `fixture` (replays `data/fixtures/search_results.jsonl`), anything else: DuckDuckGo via `ddgs` |
| `SEARXNG_URL` | unset | `http://searxng:8080` | required when `SEARCH_PROVIDER=searxng` |
| `ALLOWED_DOMAINS` | empty | from `.env` | extra evidence domains on top of the source registry. Prefer registry rows (`maintenance source add`) |
| `SITEMAPS` | `false` | - | also discover documents from the sitemaps and feeds of allowed domains |
| `FETCH_WORKERS` | `2` | - | pages downloaded in parallel (1 to 8) |

### Models

| Variable | Default | Production | What it does |
|---|---|---|---|
| `EMBED_MODEL` | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | `openai:Qwen/Qwen3-Embedding-0.6B` | embedder. `openai:<model>` = an OpenAI-compatible server; `model2vec:<repo>` = a model2vec static model on the CPU; `hashing` = offline stub; anything else = a local fastembed model. At most 1024 dimensions |
| `EMBED_BASE_URL` | unset | `https://goethe:8443/v1` | endpoint for `openai:` embeddings |
| `EMBED_API_KEY` | unset | Goethe key | its key |
| `RERANKER` | `none` | `goethe` | `none`, `off` or empty: no reranker. Anything else: the `/rerank` server at `RERANK_BASE_URL` |
| `RERANK_BASE_URL` | unset | `https://goethe:8443/v1` | rerank endpoint; required when a reranker is on |
| `RERANK_API_KEY` | unset | Goethe key | its key |
| `RERANK_MODEL` | `BAAI/bge-reranker-v2-m3` | `paper-trail/bge-reranker-v2-m3-bf16` | model id the rerank server knows |
| `RERANK_K` | `20` | - | passages sent to the reranker (1 to 20) |
| `TYPESAFE_API_KEY` | unset | set | TypeSafe's Jev answers whether a commitment can be checked and how each found passage relates to it. Unset: every commitment is searched and the rules suggest the relationship. Server-side only |
| `JUDGE_MODEL` | `jev-1.14.0` | - | the Jev model |
| `RERANK_BATCH` | `2` | `20` | passages per rerank request (1 to 20); a GPU server takes all 20 at once |
| `LLM_BASE_URL` | unset | `https://goethe:8443/v1` | OpenAI-compatible chat endpoint for extraction and notes. Unset: nothing is extracted |
| `LLM_API_KEY` | unset | Goethe key | its key |
| `LLM_MODEL` | empty | `jismailov/paper-trail-extract-4b` | model id; extraction needs both this and `LLM_BASE_URL` |
| `LLM_WINDOW` | `4` | `1` | pages per LLM call (1 to 16); small models want 1 |
| `LLM_CONCURRENCY` | `1` | `4` | LLM calls in flight (1 to 8); match the server's max concurrency |
| `PAGE_PREFILTER` | unset | unset | path to a prefilter model file (`src/paper_trail/ml/models/hu_pf1.json` for Hungarian strategies); pages it scores as unlikely to hold a commitment are skipped before the LLM reads them |
| `MODEL_CA_BUNDLE` | unset | `/run/goethe/server.crt` | CA certificate for model servers only (Goethe's self-signed one). Public sites are still verified normally |
| `MODEL_CACHE` | `data/models` | `/app/model-cache` | where downloaded models (fastembed, GLiNER) are kept |
| `HF_TOKEN` | unset | unset | enables `POST /api/translate` (Hugging Face inference API). Never active in production |
| `MT_MODEL` | `Helsinki-NLP/opus-mt-<language>-en` | unset | translation model override |

### Outside the app's settings

| Variable | Used by | What it does |
|---|---|---|
| `TEST_DATABASE_URL` | the test suite, `scripts/ops/check_postgres.py` | owner login on a **throwaway** pgvector server |
| `FRONTEND_DIR` | the API | the built review app served at `/` when it exists (default `frontend/dist`; `/app/frontend/dist` in the image) |
| `API_CACHE_SECONDS` | the API | `0` (off). Seconds a CDN may cache `GET /api` responses. Only for read-only deployments such as the public demo |
| `DB_TRANSACTION_POOLER` | the API's database engine | set to `1` behind a transaction-mode pooler (e.g. Supabase port 6543) to turn off prepared statements |
| `DB_POOL_SIZE`, `DB_MAX_OVERFLOW` | the API's database engine | connection pool size (default 5) and overflow (default 5); serverless deployments set both low |
| `EMBED_ID`, `RERANK_ID`, `LLM_ID` | `goethe-phase.sh` | override the model ids each phase loads |
| `HF_HOME`, `XDG_CACHE_HOME`, `OMP_NUM_THREADS`, `TOKENIZERS_PARALLELISM` | Compose | library cache locations and CPU thread limits |

The deployment's own `.env` (passwords, domain, Goethe key and so on) is covered on [[Deployment]].

## Make targets

| Command | What it does |
|---|---|
| `make setup` | `uv sync`: install dependencies into `.venv/` |
| `make dev` | the API, and the built review app if present, on http://localhost:8000 with auto-reload (`uvicorn paper_trail.api.app:app`) |
| `make frontend-dev` | the Vite dev server for the review app; proxies `/api` to port 8000 |
| `make frontend-build` | `npm ci` and build the review app into `frontend/dist` |
| `make api-types` | regenerate `frontend/openapi.json` and `frontend/src/api/schema.d.ts` after changing the API |
| `make test` | `uv run pytest -q`; needs `TEST_DATABASE_URL` |
| `make check` | what CI gates on: the tests (including the architecture test), then `uvx pre-commit run --all-files` (ruff, uv-lock), then the frontend's lint, tests and build (CI also runs knip) |
| `make fmt` | run the pre-commit fixers |
| `make clean` | remove `.pytest_cache`, `.ruff_cache`, `frontend/dist` |

A few features need optional dependency groups: `uv sync --extra parsing` for Docling, `--extra hungarian` for spaCy (which huSpaCy needs), and `--extra ner` for GLiNER.

## Maintenance CLI

`python -m paper_trail.maintenance --help` lists everything. One gotcha: `reset`, `rerun` and `source` read `DATABASE_URL` from the environment only, not from `.env`, and they need the owner login. `profile` and `notes` use the normal settings.

| Command | What it does |
|---|---|
| `reset` | dry run: count the generated rows that would be erased |
| `reset --yes` | erase them in one transaction: unreviewed links; evidence, money and artifact links nothing decided points at; unreviewed candidates that never became commitments; finished jobs; orphaned notes |
| `reset --cache --yes` | also drop fetched pages and passage vectors |
| `reset --everything --yes` | empty every table, **human decisions and the source registry too**; only language profiles and places stay. Take a backup first |
| `rerun` | queue an evidence search for every commitment (a waiting identical job is reused) |
| `rerun --ingest NAME --title T --publisher P [--url U]` | also re-extract a document first; `--ingest` can repeat |
| `source add URL --publisher P [--title T] [--jurisdiction J]` | add or update a registry source. `J` is one of `district_municipality`, `metropolitan_municipality`, `public_utility_water`, `public_utility_heating`, `national_government`; omit it for the municipality's own sites |
| `source list` | print the registry with each source's owner |
| `profile import FILE` | load a language profile JSON (validated first). Examples: `tests/fixtures/profiles/hu.json`, `en.json` |
| `profile export CODE` | print a stored profile as JSON |
| `corpus list HOST` | queue listing every URL a site's sitemaps and feeds name, with each one's kind and date (cheap) |
| `corpus build HOST [--batches N] [--size S]` | queue reading the next listed documents, newest first and taking turns across kinds, since the strategy's year; small batches so evidence searches get their turn |
| `corpus status [--host HOST]` | how many of each site's documents are listed, indexed, failed or skipped |
| `notes import FILE` | load notes from a JSONL file, one note per line (all lines validated first) |
| `notes generate [--links] [--redo] [--limit N]` | have the LLM write notes for unreviewed candidates (and links with `--links`); needs the extraction phase |

The job worker itself starts with `python -m paper_trail.worker`, and it needs `PROCESS_ROLE=worker` and the `paper_trail_worker` login.

## Scripts

| Script | What it does |
|---|---|
| `scripts/ops/check_postgres.py` | integration check of migrations, roles, triggers, queue and index against an empty throwaway database (`TEST_DATABASE_URL`) |
| `scripts/ops/seed_gazetteer.py AREA [--admin-level N]` | seed `places` with an area's streets, squares and parks from OpenStreetMap. Level 9 = a Budapest district, 8 = most towns |
| `scripts/ml/check_gold.py FILES --docs DIR --out FILE [--sample N]` | keep only gold rows whose quote is really on their page; print failures and N survivors per document for a spot check |
| `scripts/ml/eval_extraction.py --gold FILE --docs DIR --base-url URL --model M --key-file K [--ca CRT] [--concurrency N] [--out FILE] [--dump FILE] [--baseline FILE]` | score an LLM extractor per document; `--baseline` is the ship gate ([[Models]]) |
| `scripts/ml/eval_silver_pages.py --labels FILE --sample FILE --base-url URL --model M [--lang hu] [--out FILE]` | score the extractor page by page against hand-labelled pages (positive, negative, uncertain), with Wilson intervals |
| `scripts/ml/eval_cpr_targets.py --parquet FILE --base-url URL --model M [--split dev\|test\|all] [--out FILE]` | score target detection on Climate Policy Radar's national-climate-targets passages against a regex baseline, with bootstrap intervals; the geography-grouped test half is for one final run |
| `scripts/ml/benchmark_retrieval.py CORPUS [--model M] [--base-url U] [--rerank-url U] [--ts-config C] [--k N]` | recall and MRR of the hybrid index on labelled passages (`DATABASE_URL` = a scratch database) |
| `scripts/ml/finetune/build_dataset.py --doc ID=PDF --out FILE [--holdout ID] [--gold FILE]` | turn review decisions into training examples |
| `scripts/ml/finetune/lora_job.py BASE DATASET OUT_REPO` | LoRA fine-tune as a Hugging Face Job; `OUT_REPO` = `-` for a smoke run |
| `scripts/ml/quantize/build_calibration.py EXPORT_DIR OUT` | pick 512 calibration passages |
| `scripts/ml/quantize/awq_job.py BASE CALIBRATION OUT_REPO` | 4-bit AWQ as a Hugging Face Job, to a private repository |
| `deploy/zakazserver/goethe-phase.sh retrieval\|extraction\|status` | switch or show the GPU phase |
| `deploy/zakazserver/backup.sh` | the backup loop (`once` for a single run); runs inside the `backup` service |
| `deploy/zakazserver/restore-check.sh DIR` | verify and test-restore a backup into a throwaway container |

## REST API

Reads and decisions answer straight away. Ingest and evidence search take longer, so they answer `202` with a job, and you poll `GET /api/jobs/{id}` until its `status` is `done` or `failed`. A ✓ in the Key column means the endpoint needs the `X-Review-Key` header whenever `REVIEW_KEY` is set, and you get `403` without it.

| Endpoint | Key | What it does |
|---|---|---|
| `GET /healthz` | | liveness |
| `GET /readyz` | | database write check in a rolled-back transaction; `503` on failure |
| `GET /api/meta` | | what this deployment runs: embedder, reranker, search provider, whether an LLM is configured, `review_required`, language profile loaded, glossary |
| `GET /api/documents` | | ingested documents |
| `GET /api/documents/available` | | files in the document folder |
| `POST /api/documents/ingest` | ✓ | job: extract candidates. Body: `name`, `title`, `publisher`, optional `url`. `404` if the file isn't there |
| `GET /api/candidates` | | candidates with their notes; `?status=unreviewed\|accepted\|rejected` |
| `POST /api/candidates/{id}/accept` | ✓ | confirm, optionally with `kind`, `title`, `parent_id`; returns `commitment_id`. `422` without a verified receipt |
| `POST /api/candidates/{id}/reject` | ✓ | reject |
| `POST /api/candidates/bulk` | ✓ | `accept: [ids]`, `reject: [ids]`, `reject_rest: true` rejects every remaining unreviewed candidate |
| `GET /api/commitments` | | confirmed commitments |
| `POST /api/commitments/{id}/find-evidence` | ✓ | job: evidence search; an identical waiting job is reused |
| `POST /api/commitments/{id}/jurisdiction` | ✓ | set the asset owner: `{"jurisdiction": "public_utility_water"}` |
| `GET /api/links` | | links with evidence, money and notes; `?status=`, `?commitment_id=`, `?lite=true` drops passages and money |
| `GET /api/links/{id}` | | one link with its full evidence |
| `POST /api/links/{id}/decide` | ✓ | `{"decision": "accept"\|"reject", "relationship": ...}` |
| `POST /api/links/bulk` | ✓ | `accept: [ids]`, `relationships: {id: relationship}`, `reject: [ids]` |
| `GET /api/trail` | | every commitment with accepted evidence, status, budget states, findings and gaps |
| `GET /api/jobs?kind=ingest\|find_evidence` | | jobs of that kind still queued or running |
| `GET /api/jobs/{id}` | | one job: status, progress, result, error |
| `POST /api/translate` | | up to 50 texts of up to 4,000 characters to English; `503` unless `HF_TOKEN` is set outside production |

Relationship values: `direct_implementation`, `supporting`, `budget`, `related_but_indirect`, `probably_unrelated`.

Every response carries an `X-Request-ID` header, and every request gets logged as one JSON line with that id, the path, the status and the duration, so you can match a complaint to a log line.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `j` / `k` | next / previous row |
| `x` | select the row for bulk actions |
| `c` | confirm (in *To confirm*) |
| `r` | reject (in *To confirm*) |
| `s` | find evidence (in *To search*) |
| `/` | focus the search box |

[[Reviewing]] explains what each of these does in context. For where the settings live in production, see [[Deployment]], and for the tables behind the endpoints, see [[Database]].
