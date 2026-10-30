Running Paper Trail on your own machine. For the production server see
[[Deployment]].

## Requirements

Python 3.12+, [uv](https://docs.astral.sh/uv/) and Node 24. No cloud
account and no keys.

```sh
git clone https://github.com/unnobatroo/paper-trail
cd paper-trail
make setup      # uv sync + npm ci
make dev        # API on :8000, web on :3000
```

Open http://localhost:3000. Locally the app uses SQLite
(`data/processed/paper_trail.db`), file caches under
`data/processed/fetched/`, the documents in `data/source_documents/` and
in-process background jobs. `data/` is never committed. To start over,
delete the SQLite file.

Settings come from environment variables or a gitignored `.env` (copy
`.env.example`); every variable is listed in [[Reference]]. The frontend
reads `web/.env.local` (copy `web/.env.local.example`), whose only
setting is `NEXT_PUBLIC_API_URL`.

## Offline vs real

The default embedder downloads a ~220 MB multilingual model on the first
real search and queries DuckDuckGo. For fully offline work:

```sh
PAPER_TRAIL_EMBED_MODEL=hashing    # deterministic stub, results meaningless
PAPER_TRAIL_RERANKER=none
PAPER_TRAIL_SEARCH=fixture         # replays data/fixtures/search_results.jsonl
```

## Using the GPU server's models

The production models run on the server behind Goethe (see [[Models]]).
Reach them through an SSH tunnel to the gateway and trust its
certificate:

```sh
ssh -N -L 18443:172.17.0.1:8443 <server>
scp <server>:.goethe/nginx/certs/server.crt ~/.config/paper-trail/goethe.crt
```

```sh
PAPER_TRAIL_EMBED_MODEL=openai:Qwen/Qwen3-Embedding-0.6B
PAPER_TRAIL_EMBED_BASE_URL=https://localhost:18443/v1
PAPER_TRAIL_EMBED_API_KEY=<goethe key>
PAPER_TRAIL_RERANKER=goethe
PAPER_TRAIL_RERANK_BASE_URL=https://localhost:18443/v1
PAPER_TRAIL_RERANK_API_KEY=<goethe key>
PAPER_TRAIL_RERANK_BATCH=20
PAPER_TRAIL_LLM_BASE_URL=https://localhost:18443/v1
PAPER_TRAIL_LLM_API_KEY=<goethe key>
PAPER_TRAIL_LLM_MODEL=unnobatroo/paper-trail-qwen3-4b-instruct-hu-awq
PAPER_TRAIL_LLM_WINDOW=1
PAPER_TRAIL_LLM_CONCURRENCY=4
PAPER_TRAIL_MODEL_CA_BUNDLE=$HOME/.config/paper-trail/goethe.crt
```

Only one GPU phase is loaded at a time, so ingest needs the extraction
phase and evidence search the retrieval phase ([[Deployment]]).
Gateway allowlisting is described there too.

Things to know:

- Vectors are cached per model name, so switching embedding models means
  re-embedding (`maintenance reset --cache` on Postgres, delete
  `data/processed/fetched/` on SQLite).
- The pgvector column is `vector(1024)`; pick models with at most 1024
  dimensions.

## Checks

```sh
make test     # pytest (offline, ~100 tests) + vitest
make check    # what CI runs: tests, pre-commit (ruff, uv-lock), eslint, next build
make fmt      # pre-commit fixes
```

The test suite is offline by design: SQLite, stub embeddings and fixture
search. Postgres-specific behaviour (roles, queue races, HNSW) is checked
separately against a disposable database, see [[Database]].

## Frontend types are generated

The TypeScript types for the API are generated from FastAPI's OpenAPI
schema; never edit `web/src/lib/api-schema.ts` by hand. After changing a
backend model or endpoint:

```sh
uv run python scripts/ops/export_openapi.py && (cd web && npm run gen:api)
```

Two tests fail when either the snapshot (`web/openapi.json`) or the
generated file is stale.

## The frontend

Next.js (App Router, TypeScript, Tailwind) on open-source pieces:

| What for | Library |
|---|---|
| Fetching, caching, job polling | TanStack Query |
| Forms and validation | react-hook-form + zod |
| Filters and search in the URL | nuqs |
| Tables | TanStack Table v9 |
| Components | shadcn/ui (Base UI + Tailwind) |
| Toasts, icons, dark mode | sonner, lucide, next-themes |

Rows are built in `web/src/lib/workspace.ts`; evidence searches are
started and followed (also after a reload) in
`web/src/lib/use-search-jobs.ts`. The production build is a standalone
image that calls the API on the same origin.
