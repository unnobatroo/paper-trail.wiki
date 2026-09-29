Everything you need to work on Paper Trail locally — no cloud accounts
required.

## Prerequisites

- Python **3.12+**
- [`uv`](https://docs.astral.sh/uv/) (recommended) — or plain pip/venv
- ~2 GB disk for local models on first *real* evidence search
  (tests need none)

## Setup

```bash
git clone https://github.com/unnobatroo/paper-trail
cd paper-trail
uv sync                 # creates .venv, installs deps + the project
uv run pytest           # 43 tests, fully offline — that's the contract
```

## Run the app

```bash
uv run streamlit run app.py                            # UI
uv run uvicorn paper_trail.api.app:app --app-dir src   # API (:8000)
```

### Offline / keyless development

```bash
# .env for a fully local, deterministic run:
PAPER_TRAIL_EMBED_MODEL=hashing   # stub vectors — pipeline runs, results meaningless
PAPER_TRAIL_RERANKER=none
PAPER_TRAIL_SEARCH=fixture        # replays data/fixtures/search_results.jsonl
```

`fixture` reads cached search hits from `data/fixtures/` (gitignored —
create it yourself); `hashing` gives deterministic pseudo-vectors. This is
exactly what the test suite does.

### With real inference, no keys

Drop the env overrides — the defaults download `multilingual-e5-large`
+ `bge-reranker-v2-m3` (~2 GB) into `data/models/` on first search and
run on CPU.

### With Supabase

See [[Deployment]] — migrations 001 + 002 once, then
`SUPABASE_URL`/`SUPABASE_KEY` in `.env` and everything (rows, page cache,
embeddings, PDFs) lives in Postgres/Storage.

## Repository layout

```text
app.py                        Streamlit entry point (thin — wiring is elsewhere)
src/paper_trail/
  bootstrap.py                build_state(): one wiring path for UI + API
  api/                        FastAPI app
    app.py                    create_app(), CORS
    deps.py                   process-cached AppState + JobRunner
    jobs.py                   in-memory background jobs
    schemas.py                request/response shapes
    routers/                  meta · documents · candidates · commitments
                              · links · trail · jobs · translate
  domain/                     enums + pydantic models (the honesty contract)
  ml/                         embeddings · rerank · extraction · entities · matching
  sources/                    pdf · fetch · web_search · official_docs · document_store
  services/                   ingestion · evidence · review · metrics · translation
  repositories/               store.py (SQLite) · supabase_store.py (rows)
                              cache.py (file caches) · supabase_index.py (pgvector)
  presentation/               the three Streamlit screens
tests/                        all offline — stub providers, tmp SQLite
experiments/                  benchmark harness + results (retrieval was tuned here)
data/                         gitignored — pull seed PDFs + benchmark via scripts/pull_data.py
scripts/                      reset_demo_state.py · push_data.py · pull_data.py
supabase/migrations/          001_schema.sql · 002_pgvector.sql · 003_jobs.sql
```

## Conventions

- **pyproject first.** Dependencies go in `pyproject.toml`, then
  `uv lock` and regenerate `requirements.txt` (Streamlit Cloud reads it):
  `uv export --format requirements-txt --no-hashes --no-dev --no-group ml`
- **Interfaces, not ifs.** New providers implement the ABC
  (`EmbeddingProvider`, `Reranker`, `SearchProvider`, `PageStore`,
  `VectorIndex`, `DocumentStore`) and are picked by settings.
- **No network in tests.** Inject `FixtureSearch`, `HashingProvider`,
  a stubbed `fetcher`, tmp-path SQLite — see `tests/test_api.py` for the
  pattern (env vars cleared via monkeypatch to defeat `.env`).
- **Honesty rules are load-bearing.** Provenance fields
  (`source_page`, `source_excerpt`, `excerpt_on_page`) are never optional
  for pipeline output; status/money claims quote the source.
- **Repositories hold no connections.** New storage methods follow the
  per-operation-connection pattern (see `store.py`) or the stateless
  Supabase client.

## Testing

```bash
uv run pytest                 # everything
uv run pytest tests/test_api.py -x          # REST layer only
uv run pytest -k retrieval                  # one area
```

The suite runs in ~10 s, no keys, no network. If a change needs a real
service, that belongs in an experiment script, not the test suite.

## Benchmarks (optional)

`experiments/` contains the retrieval evaluation harness — the numbers
that froze the current pipeline (chunk size, top-k, reranker choice) live
in `experiments/results/`. These scripts are heavier (real models, real
fetches) and are *not* part of the test suite.

## Frontend (`web/`)

```bash
cd web
cp .env.local.example .env.local   # NEXT_PUBLIC_API_URL=http://localhost:8000
npm install && npm run dev         # → http://localhost:3000
```

Stack: Next.js App Router + TypeScript + Tailwind + shadcn/ui primitives;
TanStack Query for fetching/polling, react-hook-form + zod for forms,
nuqs for URL-synced filter state, sonner toasts, lucide icons,
next-themes. Check with `npm run build` (typechecks) and `npm run lint`.
