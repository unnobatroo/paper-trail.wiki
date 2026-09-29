# Deployment

Three deployment profiles, from "it runs" to "production".

## Profile A — everything local

The default: SQLite + file caches + local ONNX models + local PDFs.
Good for demos and development; all state lives under `data/`.

```bash
uv sync && uv run streamlit run app.py
```

## Profile B — Supabase for all data (recommended)

```mermaid
flowchart LR
    subgraph Deploy["Your deployment"]
        API["FastAPI container<br/>(Render / Fly / any host)"]
        UI["Streamlit Cloud<br/>or Vercel frontend (phase 2)"]
    end
    subgraph Supa["Supabase project"]
        PG[("Postgres + pgvector<br/>rows · pages · chunks")]
        ST[("Storage<br/>source-documents bucket")]
    end
    UI --> API
    API --> PG
    API --> ST
```

### 1. Create the schema

Supabase dashboard → SQL Editor → run, in order:

1. `supabase/migrations/001_schema.sql` — domain tables
2. `supabase/migrations/002_pgvector.sql` — pgvector extension, `pages`,
   `chunks`, `match_chunks()` RPC, `source-documents` bucket
3. `supabase/migrations/003_jobs.sql` — durable background-job queue

### 2. Push the seed PDFs

```bash
export SUPABASE_URL=https://<project>.supabase.co
export SUPABASE_KEY=<service_role key>
uv run python scripts/push_data.py
```

### 3. Configure

```bash
SUPABASE_URL=…
SUPABASE_KEY=…                       # service_role — server-side only
PAPER_TRAIL_STORAGE_BUCKET=source-documents
PAPER_TRAIL_API_ORIGINS=https://your-frontend.example
# hosted inference (optional; else local ONNX models are used):
PAPER_TRAIL_EMBED_MODEL=jina
PAPER_TRAIL_RERANKER=jina
JINA_API_KEY=…
HF_TOKEN=…                           # HU→EN translation
```

With these set, **no application data lives in the repo or on server
disk** — rows, fetched pages, embeddings and PDFs are all in Supabase.

### 4. Run the API

The `Dockerfile` builds the API container:

```bash
docker build -t paper-trail .
docker run -p 8000:8000 --env-file .env paper-trail
# → uvicorn paper_trail.api.app:app on $PORT (default 8000)
```

Works on Render, Fly.io, Railway, or any container host. Job state lives
in the `jobs` table, so any worker can claim queued work and every
instance sees the same statuses — the API is horizontally scalable
(see [[Architecture]]).

## Profile C — Streamlit Community Cloud (legacy demo UI)

Deploys straight from this repo:

1. New app → repo `unnobatroo/paper-trail`, branch `main`, file `app.py`
2. Secrets → paste from `.streamlit/secrets.example.toml` (fill in keys)
3. `requirements.txt` is the build input (regenerate with
   `uv export --format requirements-txt --no-hashes --no-dev --no-group ml`)

## Verification checklist

- [ ] `GET /healthz` → `{"ok": true}`
- [ ] `GET /api/meta` → `"storage": "supabase"`
- [ ] `POST /api/documents/ingest` with `name: "jozsefvaros_klimastrategia_2021.pdf"` → job completes with `candidates > 0`
- [ ] After a `find-evidence` run, `pages` and `chunks` tables have rows
- [ ] Re-running `find-evidence` does not re-fetch or re-embed

## Notes

- **Service key stays server-side.** It bypasses RLS; never ship it to a
  browser. Frontend auth (Supabase Auth + row-level policies) arrives
  with the phase-2 web UI.
- **Resetting state**: `uv run python scripts/reset_demo_state.py`
  clears domain rows in both profiles and keeps caches.
- **Migrations are manual** — run them in the SQL editor; there is no
  CI-managed migration runner yet.
