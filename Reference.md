This page lists every setting, command, script, and API endpoint. For the
keyboard shortcuts, see [[Reviewing]]. For the database schema, see
[[Database]]. Any running instance also serves interactive API documentation at
`/docs`.

## Settings

Settings are environment variables or lines in a `.env` file in the repository
root, which git ignores. When both set the same variable, the environment
variable wins. All settings are defined in `src/paper_trail/settings.py`.

### Runtime

These settings control how the processes run.

| Variable | Default | Description |
|---|---|---|
| `APP_ENV` | `development` | `development`, `test`, or `production`. Production refuses to start unless `JOB_MODE=external`, the API has a `REVIEW_KEY` of 32 or more characters, and embeddings come from an `openai:` model at `EMBED_BASE_URL`. |
| `DATABASE_URL` | Required | PostgreSQL connection string (`postgresql://...`), the only store. |
| `PROCESS_ROLE` | `api` | Which process this is. The worker refuses to run unless it's `worker`. |
| `JOB_MODE` | `internal` | `internal` runs jobs in a thread pool inside the API (development). `external` only queues them in Postgres for the worker. |
| `REVIEW_KEY` | Empty | Shared secret for every change. Empty means open review, which is fine locally. |
| `DEPLOYMENT` | Empty | A label beside the name in the app's header, such as the municipality's name. |
| `PUBLIC_URL` | Unset | The address readers know the site by, such as `https://example.org`, for the links in the feed and in shared previews. When unset, the address each request came in on. |
| `API_ORIGINS` | Empty | Comma-separated CORS origins for other clients of the REST API. The app is same-origin and doesn't need it. |

### Documents and language

These settings control how documents are read.

| Variable | Default | Description |
|---|---|---|
| `DOCUMENT_DIR` | `data/source_documents` | Folder that **Ingest** lists PDFs from. Docling writes parsed output to `parsed/` inside it. |
| `SOURCE_LANGUAGE` | `hu` | Code of the language profile to load from the database. |
| `BASELINE_YEAR` | Inferred | The strategy's year; evidence published earlier can only be background. When unset, the earliest `/YYYY/MM/` in a document URL. |
| `PARSER` | `pypdf` | PDF reader. `docling` adds layout, tables, and OCR on the CPU (needs the `parsing` extra); pypdf stays the fallback. |
| `NER` | `none` | `gliner` finds organizations, places, and dates (needs `uv sync --extra ner`). `none` finds only bare years. |
| `MAX_DOC_CHARS` | `4000000` | Emergency size limit per fetched document. Longer text is cut, with a warning. |

### Evidence search

These settings control where the search looks.

| Variable | Default | Description |
|---|---|---|
| `SEARCH_PROVIDER` | `ddgs` | `searxng` (a private instance), `fixture` (replays `data/fixtures/search_results.jsonl`), or anything else for DuckDuckGo through `ddgs`. |
| `SEARXNG_URL` | Unset | Required when `SEARCH_PROVIDER=searxng`. |
| `ALLOWED_DOMAINS` | Empty | Extra evidence domains on top of the source registry. Prefer registry rows (`maintenance source add`). |
| `SITEMAPS` | `false` | Also find documents in the sitemaps and feeds of allowed domains. |
| `FETCH_WORKERS` | `2` | Pages downloaded in parallel (1 to 8). |
| `SAVE_COPIES` | `true` | Keep a public copy of each confirmed source on the Wayback Machine; see [[How-It-Works]]. `false` never asks archive.org. Set it for both the API and the worker. |

### Models

These settings select the models and their servers.

| Variable | Default | Description |
|---|---|---|
| `EMBED_MODEL` | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | The embedder. `openai:<model>` uses an OpenAI-compatible server, `model2vec:<repo>` a static model on the CPU, `hashing` an offline stub, and anything else a local fastembed model. At most 1,024 dimensions. |
| `EMBED_BASE_URL` | Unset | Endpoint for `openai:` embeddings. |
| `EMBED_API_KEY` | Unset | Its key. |
| `RERANKER` | `none` | `none`, `off`, or empty for no reranker; anything else uses the `/rerank` server at `RERANK_BASE_URL`. |
| `RERANK_BASE_URL` | Unset | Rerank endpoint, required when a reranker is on. |
| `RERANK_API_KEY` | Unset | Its key. |
| `RERANK_MODEL` | `BAAI/bge-reranker-v2-m3` | Model ID the rerank server knows. |
| `RERANK_K` | `20` | Passages sent to the reranker (1 to 20). |
| `RERANK_BATCH` | `2` | Passages per rerank request (1 to 20). A GPU server takes all 20 at once. |
| `TYPESAFE_API_KEY` | Unset | Turns on the judge: TypeSafe's Jev answers whether a commitment is checkable and how each passage relates. When unset, every commitment is searched and the rules suggest the relationship. Server-side only. |
| `JUDGE_MODEL` | `jev-1.14.0` | The Jev model. |
| `LLM_BASE_URL` | Unset | OpenAI-compatible chat endpoint for extraction and notes. When unset, nothing is extracted. |
| `LLM_API_KEY` | Unset | Its key. |
| `LLM_MODEL` | Empty | Model ID. Extraction needs this and `LLM_BASE_URL`. |
| `LLM_WINDOW` | `4` | Pages per LLM call (1 to 16). Small models work best with 1. |
| `LLM_CONCURRENCY` | `1` | LLM calls in flight (1 to 8). Match the server's maximum concurrency. |
| `PAGE_PREFILTER` | Unset | Path to a prefilter model file, such as `src/paper_trail/ml/models/hu_pf1.json`. Pages it scores as unlikely to hold a commitment are skipped before the LLM reads them. |
| `MODEL_CA_BUNDLE` | Unset | CA certificate for model servers only, when yours is self-signed. Public sites are verified normally. |
| `MODEL_CACHE` | `data/models` | Where downloaded models (fastembed, GLiNER) are kept. |

### Outside the app's settings

Other components read these variables.

| Variable | Used by | Description |
|---|---|---|
| `TEST_DATABASE_URL` | The test suite, `scripts/ops/check_postgres.py` | Owner login on a disposable pgvector server. |
| `FRONTEND_DIR` | The API | The built app served at `/` when it exists. Default `frontend/dist`; `/app/frontend/dist` in the image. |
| `API_CACHE_SECONDS` | The API | Seconds a CDN may cache `GET /api` responses and the pages of promises. `0` (off) by default. Only for read-only deployments such as the public demo. |
| `DB_TRANSACTION_POOLER` | The API's database engine | Set to `1` behind a transaction-mode pooler, such as Supabase port 6543, to turn off prepared statements. |
| `SAVEPAGENOW_ACCESS_KEY`, `SAVEPAGENOW_SECRET_KEY` | The worker | Optional keys of an archive.org account, meant to allow more new copies. Not tested yet. Set both as real environment variables; `.env` doesn't work for them. |
| `DB_POOL_SIZE`, `DB_MAX_OVERFLOW` | The API's database engine | Connection pool size (default 5) and overflow (default 5). Serverless deployments set both low. |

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
| `make check` | Runs what CI checks: the tests, `uv run ty check` (types), `uvx pre-commit run --all-files` (ruff, uv-lock), the front end's lint, knip, tests, and build, and `make api-types-check`. |
| `make api-types-check` | Regenerates the API types and fails if they differ from the staged or committed ones. |
| `make gold-pull`, `make gold-push` | Downloads or uploads the evaluation answer keys, a private Hugging Face dataset. Needs `hf auth login`; see [[Models]]. |
| `make fmt` | Runs the pre-commit fixers. |
| `make clean` | Removes `.pytest_cache`, `.ruff_cache`, and `frontend/dist`. |

Some features need optional dependency groups: `uv sync --extra parsing` for
Docling (scanned PDFs, tables, and Office files) and `--extra ner` for GLiNER.

## Maintenance CLI

`python -m paper_trail.maintenance --help` lists every command. `reset`,
`rerun`, `merge-duplicates`, `save-copies`, `source`, and `corpus` read
`DATABASE_URL` from the environment only, not from `.env`, and need the owner login. `profile` and `notes` use the normal
settings.

| Command | Description |
|---|---|
| `reset` | Dry run: counts the generated rows that would be erased. |
| `reset --yes` | Erases them in one transaction: unreviewed links; evidence, money, and artifact links no decision points at; unreviewed candidates that never became commitments; finished jobs; orphaned notes. |
| `reset --cache --yes` | Also drops fetched pages and passage vectors. |
| `reset --everything --yes` | Empties every table, including human decisions and the source registry. Only language profiles and places stay. Take a backup first. |
| `rerun` | Queues an evidence search for every commitment. A waiting identical job is reused. |
| `rerun --ingest NAME --title T --publisher P [--url U]` | Also re-extracts a document first. `--ingest` can repeat. |
| `merge-duplicates [--yes]` | Merges commitments with the same title and kind into one, and moves their sources and decisions onto it. When two have the same source, one version stays: the one a person decided on, or the more cautious of two different decisions. `changes` records a correction if that changes what readers saw. A dry run without `--yes`. |
| `save-copies [--limit N]` | Queues saving a copy of confirmed sources that have none, 25 by default. Each can take about a minute, and evidence searches queued after them wait. |
| `source add URL --publisher P [--title T] [--jurisdiction J] [--progress-report]` | Adds or updates a registry source. `J` is an owner code from the language profile, such as `public_utility_water`; omit it for the municipality's own sites. `--progress-report` marks the city's own progress report, which the judge then reads in full for every commitment. Adding the source again without it keeps the mark. |
| `source list` | Prints the registry with each source's owner, and which ones are progress reports. |
| `profile import FILE` | Loads a language profile JSON, validated first. Examples: `hu.json`, `en.json`, and `de.json` in `tests/fixtures/profiles/`. |
| `profile export CODE` | Prints a stored profile as JSON. |
| `corpus list HOST` | Queues listing every URL a site's sitemaps and feeds name, or a German council system's papers (OParl), with each one's kind and date. |
| `corpus build HOST [--batches N] [--size S]` | Queues reading the next listed documents: newest first, taking turns across kinds, since the strategy's year. Small batches let evidence searches run in between. |
| `corpus status [--host HOST]` | Shows how many of each site's documents are listed, indexed, failed, or skipped. |
| `notes import FILE` | Loads notes from a JSONL file, one per line, all validated first. |
| `notes generate [--links] [--redo] [--limit N]` | Has the LLM write notes for unreviewed candidates, and links with `--links`. Needs the LLM. |

The worker starts with `python -m paper_trail.worker` and needs
`PROCESS_ROLE=worker` and the `paper_trail_worker` login.

## Scripts

These scripts support operations and model work.

| Script | Description |
|---|---|
| `scripts/ops/check_postgres.py` | Checks migrations, roles, triggers, the queue, and the index against an empty disposable database (`TEST_DATABASE_URL`). |
| `scripts/ops/export_demo_sql.py SOURCE_URL OUT_DIR` | Writes the public demo's data as SQL; see [[Deployment]]. |
| `scripts/ops/seed_gazetteer.py AREA [--admin-level N]` | Seeds `places` with an area's streets, squares, and parks from OpenStreetMap. Level 9 is a Budapest district; 8 is most towns. |
| `scripts/ml/check_gold.py FILES --docs DIR --out FILE [--sample N]` | Keeps only gold rows whose quote is on their page; prints failures and N survivors per document for a spot check. |
| `scripts/ml/eval_extraction.py --gold FILE --docs DIR --base-url URL --model M --key-file K [--ca CRT] [--concurrency N] [--out FILE] [--dump FILE] [--baseline FILE]` | Scores an LLM extractor per document. `--baseline` is the ship gate; see [[Models]]. |
| `scripts/ml/eval_silver_pages.py --labels FILE --sample FILE --base-url URL --model M [--lang hu] [--out FILE]` | Scores the extractor page by page against hand-labeled pages, with Wilson intervals. |
| `scripts/ml/eval_cpr_targets.py --parquet FILE --base-url URL --model M [--split dev\|test\|all] [--out FILE]` | Scores target detection on Climate Policy Radar's national-climate-targets passages against a regex baseline. The test half is for one final run. |
| `scripts/ml/benchmark_retrieval.py CORPUS [--qrels FILE] [--model M] [--base-url U] [--rerank-url U] [--ts-config C] [--k N]` | Measures recall, MRR, and nDCG of the hybrid index on labeled passages. `DATABASE_URL` must be a scratch database. |
| `scripts/ml/compare_discovery.py RUN OUT` | Compares the evidence search with and without the sites' own record search. |
| `scripts/ml/export_evidence_gold.py PREFIX` | Saves reviewed evidence as a retrieval benchmark. |
| `scripts/ml/label_agreement.py FILES` | Measures how far people, and the judge, agree on evidence labels. |
| `scripts/ml/eval_page_features.py`, `eval_combined.py`, `layout_rule.py` | Train and test the page prefilter. |
| `scripts/ml/export_detector_data.py`, `train_detector.py` | Data and training for the mDeBERTa detector, which isn't used. |
| `scripts/ml/finetune/build_dataset.py --doc ID=PDF --out FILE [--holdout ID] [--gold FILE]` | Turns review decisions into training examples. |
| `scripts/ml/finetune/lora_job.py BASE DATASET OUT_REPO` | Runs a LoRA fine-tune as a Hugging Face Job. `OUT_REPO` of `-` runs a smoke test. |
| `scripts/ml/quantize/build_calibration.py EXPORT_DIR OUT` | Picks 512 calibration passages. |
| `scripts/ml/quantize/awq_job.py BASE CALIBRATION OUT_REPO` | Runs 4-bit AWQ as a Hugging Face Job, to a private repository. |

## REST API

Reads and decisions answer immediately. Ingest and evidence search answer
`202` with a job; poll `GET /api/jobs/{id}` until its `status` is `done` or
`failed`. A ✓ in the Key column means the endpoint needs the `X-Review-Key`
header when `REVIEW_KEY` is set; without it, the API returns `403`.

| Endpoint | Key | Description |
|---|---|---|
| `GET /healthz` | | Liveness. |
| `GET /readyz` | | A database write check in a rolled-back transaction; `503` on failure. |
| `GET /api/meta` | | What the deployment runs: embedder, reranker, search provider, whether an LLM is configured, `review_required`, the language profile, the possible asset owners, and the glossary. |
| `GET /api/workspace` | | The rows the app shows, each with its stage, result (`verdict`: `done`, `progress`, `reported`, `review`, `gap`, `unsearched`, or null when it isn't tracked), `done_at`, `contract_changed`, `deadline_year`, and `deadline` (`passed`, `soon`, or `later`). Filters: `?stage=`, `?type=`, `?q=`, `?headings=true`. Includes the stage counts. |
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
| `GET /api/links` | | Links with evidence, money, notes, and `saved_copy` (`url`, `captured_at`, and `has_quote`, or null); `?status=`, `?commitment_id=`, `?lite=true` drops passages and money. |
| `GET /api/links/{id}` | | One link with its full evidence. |
| `POST /api/links/{id}/decide` | ✓ | `{"decision": "accept"\|"reject", "relationship": ..., "reason": ...}`. `reason` is optional, up to 500 characters, and shown publicly. It's kept only when the decision corrects something already published. Accepting also queues a `save_copy` job. |
| `POST /api/links/bulk` | ✓ | `accept: [ids]`, `relationships: {id: relationship}`, `reject: [ids]`. Accepting also queues `save_copy` jobs. |
| `GET /api/trail` | | Every commitment with accepted evidence and when each source was confirmed (`confirmed_at`), status, budget states, findings, and gaps. |
| `GET /api/changes` | | What changed on the public record, newest first: the kind, whether it's a `correction`, the promise, the source, the relationship before and after, and the reason. An entry about the done mark has no source, and `contract_changed` says that a contract behind it was later amended or cancelled. `?limit=` (1 to 500, default 50). |
| `GET /api/promises/{id}/changes` | | The same for one promise. `404` for an unknown one. |
| `POST /api/promises/{id}/done` | ✓ | Mark the whole promise as done, or take that back: `{"done": true\|false, "reason": ...}`. `reason` is optional, shown publicly, and kept only when the mark is taken back. Returns `done_at`. `409` without a source confirmed as direct evidence. |
| `GET /api/feed.xml` | | The same as an Atom feed: one entry per promise per day, the newest 50. |
| `GET /api/promises/{id}/preview.png` | | The picture for a shared link, 1200 × 630. `404` for a promise nobody confirmed. |
| `GET /promises/{id}` | | The app's page with the promise's title and preview tags in it, for sites that show shared links. Without a preview, the plain page. Only when the built app is there. |
| `GET /api/jobs?kind=ingest\|find_evidence\|save_copy` | | Jobs of that kind still queued or running. |
| `GET /api/jobs/{id}` | | One job: status, progress, result, and error. |

A promise's `{id}` is its row's `id` in `GET /api/workspace`, not the
commitment's.

Relationship values: `direct_implementation`, `supporting`, `budget`,
`related_but_indirect`, and `probably_unrelated`.

Every response carries an `X-Request-ID` header. Every request is logged as one
JSON line with that ID, the path, the status, and the duration, so you can
match a report to a log line.

## Next steps

For the public demo, see [[Deployment]]. For the tables
behind the endpoints, see [[Database]].
