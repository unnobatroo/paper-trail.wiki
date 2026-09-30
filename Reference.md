The dry stuff, all in one place: what the database looks like, what the
API exposes, and which environment variables do what. Read
[[How-It-Works]] first if you want the story; this page is for looking
things up.

## The tables

Two groups of tables live in the database — the domain data and the
system caches.

**Domain** (written by the pipeline, decided by humans):

- `documents` — the source PDFs that were ingested.
- `candidates` — extracted claims awaiting review, each with a mandatory
  page number and verbatim excerpt.
- `commitments` — candidates that a human accepted, organised in a
  parent/child tree (objectives → measures → targets).
- `evidence` — official pages/documents the finder surfaced, with the
  matched passage, extracted entities, and a status hint quoted from
  the text.
- `links` — the proposed commitment ↔ evidence relationships. Each has
  a score, a suggested relationship, human-readable reasons, and a
  `review_status` that starts at `unreviewed` no matter what.
- `budgets` — money figures quoted verbatim from evidence, typed as
  estimated cost / approved allocation / reported expenditure. Never
  merged, never invented.
- `jobs` — the durable background-job queue.

**Caches** (the cost-savers, safe to wipe):

- `pages` — fetched page text by URL; a page is fetched once, ever.
- `chunks` — chunk embeddings per (page, model). pgvector does the
  top-k search inside Postgres via the `match_chunks` function.

When Supabase isn't configured, the same shape exists locally: a SQLite
file under `data/` plus JSON files for the caches. Tests run entirely
on that path.

## The API

Everything is REST; interactive docs live at `/docs` on a running
instance. Reads and decisions are synchronous — the two long operations
(ingesting a PDF, finding evidence) return `202` with a job object, and
you poll `GET /api/jobs/{id}` until it's `done` or `failed`.

| Endpoint | What it does |
|---|---|
| `GET /healthz` | `{ok: true}` — is it up |
| `GET /api/meta` | which backend, model, and search provider are active |
| `GET /api/documents` · `GET /api/documents/available` | ingested docs · files waiting in the store |
| `POST /api/documents/ingest` | job: read a PDF into candidates |
| `GET /api/candidates` | the review queue (`?status=` to filter) |
| `POST /api/candidates/{id}/accept` · `…/reject` · `POST /api/candidates/bulk` | review decisions |
| `GET /api/commitments` | confirmed commitments |
| `POST /api/commitments/{id}/find-evidence` | job: run the evidence finder |
| `GET /api/links` | proposed links (`?status=`, `?commitment_id=`); `?lite=1` drops snippets and budgets so the review queue stays small |
| `GET /api/links/{id}` | one link with the full evidence record — what the inspector calls when you open a row |
| `POST /api/links/{id}/decide` · `POST /api/links/bulk` | accept/reject, optionally overriding the relationship |
| `GET /api/trail` | the finished record — commitments, accepted evidence, gaps |
| `GET /api/jobs/{id}` | job status, progress line, result or error |
| `POST /api/translate` | HU→EN machine translation (needs `HF_TOKEN`, else `503`) |

Writes need a key, reads don't. When `PAPER_TRAIL_API_KEY` is set,
every `POST` expects `Authorization: Bearer <key>` and answers `401`
without it — the frontend keeps it in session storage after you enter
it once (the lock icon in the sidebar). Unset means open access, which
is fine for local dev. It's a shared key, not accounts — good enough to
stop strangers from editing the record on a public deployment, not a
multi-user permission system.

CORS is `PAPER_TRAIL_API_ORIGINS`, comma-separated.

## Configuration

Everything lives in `.env` (see `.env.example`). The short list:

| Variable | Default | What it controls |
|---|---|---|
| `SUPABASE_URL` / `SUPABASE_KEY` | unset | set both → Postgres + pgvector + Storage; unset → local SQLite + files |
| `PAPER_TRAIL_EMBED_MODEL` | MiniLM (local ONNX) | `hashing` for offline stubs, `jina` for hosted, or any fastembed model name |
| `PAPER_TRAIL_API_KEY` | unset | shared key gating all mutations; unset = open |
| `PAPER_TRAIL_RERANKER` | `auto` | `auto` uses hosted Jina when `JINA_API_KEY` is set; `none` disables; a model name runs it locally |
| `PAPER_TRAIL_SEARCH` | `ddgs` | `ddgs` = live DuckDuckGo, `fixture` = offline replay for tests |
| `PAPER_TRAIL_API_ORIGINS` | `http://localhost:3000` | CORS allowlist |
| `PAPER_TRAIL_MODEL_CACHE` | `data/models` | where downloaded models live |
| `JINA_API_KEY` | unset | enables the hosted reranker under `auto` mode; `PAPER_TRAIL_EMBED_MODEL=jina` also routes embeddings through it |
| `HF_TOKEN` | unset | enables the translation endpoint |
| `PAPER_TRAIL_MAX_DOC_CHARS` | 4,000,000 | emergency document bound — truncates *and* warns |
