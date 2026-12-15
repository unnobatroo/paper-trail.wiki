This page lists every setting, command, script, API endpoint, and keyboard
shortcut. For the database schema, see [[Database]]. Any running instance also
serves interactive API documentation at `/docs`.

## Settings

Settings are environment variables or lines in a `.env` file in the repository
root, which git ignores. When both set the same variable, the environment
variable wins. All settings are defined in `src/paper_trail/settings.py`.
Production values come from `deploy/zakazserver/docker-compose.yml`; a dash
means production uses the default.

### Runtime

These settings control how the processes run.

| Variable | Default | Production | Description |
|---|---|---|---|
| `APP_ENV` | `development` | `production` | `development`, `test`, or `production`. Production refuses to start unless `JOB_MODE=external`, the API has a `REVIEW_KEY` of 32 or more characters, and embeddings come from an `openai:` model at `EMBED_BASE_URL`. |
| `DATABASE_URL` | Required | Per service | PostgreSQL connection string (`postgresql://...`), the only store. |
| `PROCESS_ROLE` | `api` | `api` or `worker` | Which process this is. The worker refuses to run unless it's `worker`. |
| `JOB_MODE` | `internal` | `external` | `internal` runs jobs in a thread pool inside the API (development). `external` only queues them in Postgres for the worker. |
| `REVIEW_KEY` | Empty | A secret (empty for the worker) | Shared secret for every change. Empty means open review, which is fine locally. |
| `DEPLOYMENT` | Empty | - | A label beside the name in the app's header, such as the municipality's name. |
| `API_ORIGINS` | Empty | - | Comma-separated CORS origins for other clients of the REST API. The app is same-origin and doesn't need it. |

### Documents and language

These settings control how documents are read.

| Variable | Default | Production | Description |
|---|---|---|---|
| `DOCUMENT_DIR` | `data/source_documents` | - | Folder that **Ingest** lists PDFs from. Docling writes parsed output to `parsed/` inside it. |
| `SOURCE_LANGUAGE` | `hu` | - | Code of the language profile to load from the database. |
| `BASELINE_YEAR` | Inferred | - | The strategy's year; evidence published earlier can only be background. When unset, the earliest `/YYYY/MM/` in a document URL. |
| `PARSER` | `pypdf` | `docling` | PDF reader. `docling` adds layout, tables, and OCR on the CPU (needs the `parsing` extra); pypdf stays the fallback. |
| `NLP` | `rules` | `huspacy` | `huspacy` adds passage entities (needs the `hungarian` extra and the model wheel). Keyword search always uses Postgres stemming. |
| `NER` | `none` | `gliner` | `gliner` finds organizations, places, and dates (needs `uv sync --extra ner`; the worker image has it). `none` finds only bare years. |
| `MAX_DOC_CHARS` | `4000000` | - | Emergency size limit per fetched document. Longer text is cut, with a warning. |

### Evidence search

These settings control where the search looks.

| Variable | Default | Production | Description |
|---|---|---|---|
| `SEARCH_PROVIDER` | `ddgs` | `searxng` | `searxng` (a private instance), `fixture` (replays `data/fixtures/search_results.jsonl`), or anything else for DuckDuckGo through `ddgs`. |
| `SEARXNG_URL` | Unset | `http://searxng:8080` | Required when `SEARCH_PROVIDER=searxng`. |
| `ALLOWED_DOMAINS` | Empty | From `.env` | Extra evidence domains on top of the source registry. We recommend registry rows (`maintenance source add`) instead. |
| `SITEMAPS` | `false` | - | Also find documents in the sitemaps and feeds of allowed domains. |
| `FETCH_WORKERS` | `2` | - | Pages downloaded in parallel (1 to 8). |

### Models

These settings select the models and their servers.

| Variable | Default | Production | Description |
|---|---|---|---|
| `EMBED_MODEL` | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | `openai:Qwen/Qwen3-Embedding-0.6B` | The embedder. `openai:<model>` uses an OpenAI-compatible server, `model2vec:<repo>` a static model on the CPU, `hashing` an offline stub, and anything else a local fastembed model. At most 1,024 dimensions. |
| `EMBED_BASE_URL` | Unset | `https://goethe:8443/v1` | Endpoint for `openai:` embeddings. |
| `EMBED_API_KEY` | Unset | Goethe key | Its key. |
| `RERANKER` | `none` | `goethe` | `none`, `off`, or empty for no reranker; anything else uses the `/rerank` server at `RERANK_BASE_URL`. |
| `RERANK_BASE_URL` | Unset | `https://goethe:8443/v1` | Rerank endpoint, required when a reranker is on. |
| `RERANK_API_KEY` | Unset | Goethe key | Its key. |
| `RERANK_MODEL` | `BAAI/bge-reranker-v2-m3` | `paper-trail/bge-reranker-v2-m3-bf16` | Model ID the rerank server knows. |
| `RERANK_K` | `20` | - | Passages sent to the reranker (1 to 20). |
| `RERANK_BATCH` | `2` | `20` | Passages per rerank request (1 to 20). A GPU server takes all 20 at once. |
| `TYPESAFE_API_KEY` | Unset | Set | Turns on the judge: TypeSafe's Jev answers whether a commitment is checkable and how each passage relates. When unset, every commitment is searched and the rules suggest the relationship. Server-side only. |
| `JUDGE_MODEL` | `jev-1.14.0` | - | The Jev model. |
| `LLM_BASE_URL` | Unset | `https://goethe:8443/v1` | OpenAI-compatible chat endpoint for extraction and notes. When unset, nothing is extracted. |
| `LLM_API_KEY` | Unset | Goethe key | Its key. |
| `LLM_MODEL` | Empty | `jismailov/paper-trail-extract-4b` | Model ID. Extraction needs this and `LLM_BASE_URL`. |
| `LLM_WINDOW` | `4` | `1` | Pages per LLM call (1 to 16). Small models work best with 1. |
| `LLM_CONCURRENCY` | `1` | `4` | LLM calls in flight (1 to 8). Match the server's maximum concurrency. |
| `PAGE_PREFILTER` | Unset | Unset | Path to a prefilter model file, such as `src/paper_trail/ml/models/hu_pf1.json`. Pages it scores as unlikely to hold a commitment are skipped before the LLM reads them. |
| `MODEL_CA_BUNDLE` | Unset | `/run/goethe/server.crt` | CA certificate for model servers only (Goethe's self-signed one). Public sites are verified normally. |
| `MODEL_CACHE` | `data/models` | `/app/model-cache` | Where downloaded models (fastembed, GLiNER) are kept. |
| `HF_TOKEN` | Unset | Unset | Turns on `POST /api/translate` (Hugging Face inference API). Never active in production. |
| `MT_MODEL` | `Helsinki-NLP/opus-mt-<language>-en` | Unset | Overrides the translation model. |

### Outside the app's settings

Other components read these variables.

| Variable | Used by | Description |
|---|---|---|
| `TEST_DATABASE_URL` | The test suite, `scripts/ops/check_postgres.py` | Owner login on a disposable pgvector server. |
| `FRONTEND_DIR` | The API | The built app served at `/` when it exists. Default `frontend/dist`; `/app/frontend/dist` in the image. |
| `API_CACHE_SECONDS` | The API | Seconds a CDN may cache `GET /api` responses. `0` (off) by default. Only for read-only deployments such as the public demo. |
| `DB_TRANSACTION_POOLER` | The API's database engine | Set to `1` behind a transaction-mode pooler, such as Supabase port 6543, to turn off prepared statements. |
| `DB_POOL_SIZE`, `DB_MAX_OVERFLOW` | The API's database engine | Connection pool size (default 5) and overflow (default 5). Serverless deployments set both low. |
| `EMBED_ID`, `RERANK_ID`, `LLM_ID` | `goethe-phase.sh` | Override the model IDs each phase loads. |
| `HF_HOME`, `XDG_CACHE_HOME`, `OMP_NUM_THREADS`, `TOKENIZERS_PARALLELISM` | Compose | Library cache locations and CPU thread limits. |

The deployment's own `.env` (passwords, domain, Goethe key) is covered in
[[Deployment]].

## Make targets

The `Makefile` wraps the common commands.

| Command | Description |
|---|---|
| `make setup` | Runs `uv sync` to install dependencies into `.venv/`. |
| `make dev` | Runs the API, and the built app if present, on <http://localhost:8000> with auto-reload. |
| `make frontend-dev` | Runs the Vite dev server for the app; it forwards `/api` to port 8000. |
| `make frontend-build` | Runs `npm ci` and builds the app into `frontend/dist`. |
| `make api-types` | Regenerates `frontend/openapi.json` and `frontend/src/api/schema.d.ts` after an API change. |
| `make test` | Runs `uv run pytest -q`. Needs `TEST_DATABASE_URL`. |
| `make check` | Runs what CI checks: the tests, `uvx pre-commit run --all-files` (ruff, uv-lock), and the front end's lint, tests, and build. CI also runs knip. |
| `make fmt` | Runs the pre-commit fixers. |
| `make clean` | Removes `.pytest_cache`, `.ruff_cache`, and `frontend/dist`. |

Some features need optional dependency groups: `uv sync --extra parsing` for
Docling, `--extra hungarian` for spaCy (which huSpaCy needs), and
`--extra ner` for GLiNER.

## Maintenance CLI

`python -m paper_trail.maintenance --help` lists every command. `reset`,
`rerun`, `source`, and `corpus` read `DATABASE_URL` from the environment only,
not from `.env`, and need the owner login. `profile` and `notes` use the normal
settings.

| Command | Description |
|---|---|
| `reset` | Dry run: counts the generated rows that would be erased. |
| `reset --yes` | Erases them in one transaction: unreviewed links; evidence, money, and artifact links no decision points at; unreviewed candidates that never became commitments; finished jobs; orphaned notes. |
| `reset --cache --yes` | Also drops fetched pages and passage vectors. |
| `reset --everything --yes` | Empties every table, including human decisions and the source registry. Only language profiles and places stay. Take a backup first. |
| `rerun` | Queues an evidence search for every commitment. A waiting identical job is reused. |
| `rerun --ingest NAME --title T --publisher P [--url U]` | Also re-extracts a document first. `--ingest` can repeat. |
| `source add URL --publisher P [--title T] [--jurisdiction J]` | Adds or updates a registry source. `J` is `district_municipality`, `metropolitan_municipality`, `public_utility_water`, `public_utility_heating`, or `national_government`; omit it for the municipality's own sites. |
| `source list` | Prints the registry with each source's owner. |
| `profile import FILE` | Loads a language profile JSON, validated first. Examples: `tests/fixtures/profiles/hu.json`, `en.json`. |
| `profile export CODE` | Prints a stored profile as JSON. |
| `corpus list HOST` | Queues listing every URL a site's sitemaps and feeds name, with each one's kind and date. |
| `corpus build HOST [--batches N] [--size S]` | Queues reading the next listed documents: newest first, taking turns across kinds, since the strategy's year. Small batches let evidence searches run in between. |
| `corpus status [--host HOST]` | Shows how many of each site's documents are listed, indexed, failed, or skipped. |
| `notes import FILE` | Loads notes from a JSONL file, one per line, all validated first. |
| `notes generate [--links] [--redo] [--limit N]` | Has the LLM write notes for unreviewed candidates, and links with `--links`. Needs the extraction phase. |

The worker starts with `python -m paper_trail.worker` and needs
`PROCESS_ROLE=worker` and the `paper_trail_worker` login.

## Scripts

These scripts support operations and model work.

| Script | Description |
|---|---|
| `scripts/ops/check_postgres.py` | Checks migrations, roles, triggers, the queue, and the index against an empty disposable database (`TEST_DATABASE_URL`). |
| `scripts/ops/seed_gazetteer.py AREA [--admin-level N]` | Seeds `places` with an area's streets, squares, and parks from OpenStreetMap. Level 9 is a Budapest district; 8 is most towns. |
| `scripts/ml/check_gold.py FILES --docs DIR --out FILE [--sample N]` | Keeps only gold rows whose quote is on their page; prints failures and N survivors per document for a spot check. |
| `scripts/ml/eval_extraction.py --gold FILE --docs DIR --base-url URL --model M --key-file K [--ca CRT] [--concurrency N] [--out FILE] [--dump FILE] [--baseline FILE]` | Scores an LLM extractor per document. `--baseline` is the ship gate; see [[Models]]. |
| `scripts/ml/eval_silver_pages.py --labels FILE --sample FILE --base-url URL --model M [--lang hu] [--out FILE]` | Scores the extractor page by page against hand-labeled pages, with Wilson intervals. |
| `scripts/ml/eval_cpr_targets.py --parquet FILE --base-url URL --model M [--split dev\|test\|all] [--out FILE]` | Scores target detection on Climate Policy Radar's national-climate-targets passages against a regex baseline. The test half is for one final run. |
| `scripts/ml/benchmark_retrieval.py CORPUS [--qrels FILE] [--model M] [--base-url U] [--rerank-url U] [--ts-config C] [--k N]` | Measures recall, MRR, and nDCG of the hybrid index on labeled passages. `DATABASE_URL` must be a scratch database. |
| `scripts/ml/finetune/build_dataset.py --doc ID=PDF --out FILE [--holdout ID] [--gold FILE]` | Turns review decisions into training examples. |
| `scripts/ml/finetune/lora_job.py BASE DATASET OUT_REPO` | Runs a LoRA fine-tune as a Hugging Face Job. `OUT_REPO` of `-` runs a smoke test. |
| `scripts/ml/quantize/build_calibration.py EXPORT_DIR OUT` | Picks 512 calibration passages. |
| `scripts/ml/quantize/awq_job.py BASE CALIBRATION OUT_REPO` | Runs 4-bit AWQ as a Hugging Face Job, to a private repository. |
| `deploy/zakazserver/goethe-phase.sh retrieval\|extraction\|status` | Switches or shows the GPU phase. |
| `deploy/zakazserver/backup.sh` | The backup loop (`once` for a single run), run inside the `backup` service. |
| `deploy/zakazserver/restore-check.sh DIR` | Verifies a backup and test-restores it into a disposable container. |

## REST API

Reads and decisions answer immediately. Ingest and evidence search answer
`202` with a job; poll `GET /api/jobs/{id}` until its `status` is `done` or
`failed`. A ✓ in the Key column means the endpoint needs the `X-Review-Key`
header when `REVIEW_KEY` is set; without it, the API returns `403`.

| Endpoint | Key | Description |
|---|---|---|
| `GET /healthz` | | Liveness. |
| `GET /readyz` | | A database write check in a rolled-back transaction; `503` on failure. |
| `GET /api/meta` | | What the deployment runs: embedder, reranker, search provider, whether an LLM is configured, `review_required`, the language profile, and the glossary. |
| `GET /api/workspace` | | The rows the app shows, filtered on the server: `?stage=`, `?type=`, `?q=`, `?headings=true`. Includes the stage counts. |
| `GET /api/documents` | | Ingested documents. |
| `GET /api/documents/available` | | Files in the document folder. |
| `GET /api/documents/{id}/pages/{page}/image` | | A page of the strategy as an image. |
| `POST /api/documents/ingest` | ✓ | Job: extract candidates. Body: `name`, `title`, `publisher`, optional `url`. `404` if the file isn't there. |
| `GET /api/candidates` | | Candidates with their notes; `?status=unreviewed\|accepted\|rejected`. |
| `GET /api/candidates/{id}/highlight` | | Where the candidate's quote sits on its page, for the yellow marker. |
| `POST /api/candidates/{id}/accept` | ✓ | Confirm, optionally with `kind`, `title`, `parent_id`; returns `commitment_id`. `422` without a verified receipt. |
| `POST /api/candidates/{id}/reject` | ✓ | Reject. |
| `POST /api/candidates/bulk` | ✓ | `accept: [ids]`, `reject: [ids]`; `reject_rest: true` rejects every remaining unreviewed candidate. |
| `GET /api/commitments` | | Confirmed commitments, including `checkable` and `searched_at`. |
| `POST /api/commitments/{id}/find-evidence` | ✓ | Job: evidence search. An identical waiting job is reused. |
| `POST /api/commitments/{id}/jurisdiction` | ✓ | Set the asset owner: `{"jurisdiction": "public_utility_water"}`. |
| `GET /api/links` | | Links with evidence, money, and notes; `?status=`, `?commitment_id=`, `?lite=true` drops passages and money. |
| `GET /api/links/{id}` | | One link with its full evidence. |
| `POST /api/links/{id}/decide` | ✓ | `{"decision": "accept"\|"reject", "relationship": ...}`. |
| `POST /api/links/bulk` | ✓ | `accept: [ids]`, `relationships: {id: relationship}`, `reject: [ids]`. |
| `GET /api/trail` | | Every commitment with accepted evidence, status, budget states, findings, and gaps. |
| `GET /api/jobs?kind=ingest\|find_evidence` | | Jobs of that kind still queued or running. |
| `GET /api/jobs/{id}` | | One job: status, progress, result, and error. |
| `POST /api/translate` | | Up to 50 texts of up to 4,000 characters, to English. `503` unless `HF_TOKEN` is set outside production. |

Relationship values: `direct_implementation`, `supporting`, `budget`,
`related_but_indirect`, and `probably_unrelated`.

Every response carries an `X-Request-ID` header. Every request is logged as one
JSON line with that ID, the path, the status, and the duration, so you can
match a report to a log line.

## Keyboard shortcuts

Shortcuts work in **Review** when you aren't typing and no dialog is open.

| Key | Action |
|---|---|
| `j` / `k` | Next or previous row (in **To review**, match) |
| `x` | Select the row for bulk actions |
| `c` | Confirm the row, or the open match with the chosen relationship |
| `r` | Reject the row or the open match |
| `1` to `5` | Choose how the open match relates |
| `s` | Find evidence (in **To search**) |
| `/` | Go to the search box |
| `?` | Show the shortcuts |

[[Reviewing]] explains each one in context.

## Next steps

For where settings live in production, see [[Deployment]]. For the tables
behind the endpoints, see [[Database]].
