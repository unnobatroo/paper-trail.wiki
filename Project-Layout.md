This page maps the repository: what each folder and package is for, and how
the layers depend on each other. Read it before your first change. If the app
isn't running yet, follow [[Getting-Started]] first.

## The layers

The code is stacked in layers. Each arrow points from a package to the packages
it imports.

```mermaid
flowchart TD
    UI["frontend/<br/>React app"] -->|"HTTP /api"| API["api/<br/>FastAPI routers, schemas"]
    API --> SVC["services/<br/>ingestion, evidence, corpus, review, trail"]
    SVC --> ML["ml/<br/>models, extraction, judge, audit rules"]
    SVC --> SRC["sources/<br/>fetch, parse, chunk, search, sitemaps"]
    SVC --> REPO["repositories/<br/>Postgres store, index, corpus"]
    API --> JOBS["jobs/<br/>job record, runners, queue"]
    JOBS --> REPO
    REPO --> SRC
    ML --> DOM["domain/<br/>models and enums, no I/O"]
    SRC --> DOM
    REPO --> DOM
    BOOT["bootstrap.py<br/>builds everything from settings"] -.-> SVC
```

Imports only go down. `domain/` imports nothing of the project's own, nothing
below `api/` knows about a web framework, and the app in `frontend/` talks to
the API only over HTTP. This keeps each rule, such as "a candidate needs a
verified receipt," in one place. `tests/test_architecture.py` runs
[import-linter](https://import-linter.readthedocs.io/) against the layers
contract in `pyproject.toml`, so an upward import fails the tests.

`bootstrap.py` is the one place that reads settings and wires the concrete
pieces (embedder, parser, search provider, judge) into an `AppState`. The API,
the worker, the scripts, and the tests all start from it.

## Follow one click

This sequence shows what happens when a reviewer presses `c` on a candidate.

```mermaid
sequenceDiagram
    actor Rev as Reviewer
    participant Page as frontend/src/pages/workspace-page.tsx
    participant Router as api/routers/candidates.py
    participant Svc as services/review_service.py
    participant Store as repositories/store.py

    Rev->>Page: press c
    Page->>Router: POST /api/candidates/{id}/accept (with X-Review-Key)
    Router->>Svc: accept_candidate()
    Svc->>Svc: receipt verified?
    Svc->>Store: create commitment, guess asset owner, mark candidate accepted
    Store-->>Svc: commitment id
    Svc-->>Router: commitment
    Router-->>Page: commitment_id (or 403 / 404 / 422)
    Page-->>Rev: "Confirmed as a commitment."
```

- The key handler in `workspace-page.tsx` sends the request with the saved
  review key.
- `accept()` in `api/routers/candidates.py` checks the key and turns errors into
  `403`, `404`, or `422`.
- `accept_candidate()` in `services/review_service.py` checks the receipt,
  creates the commitment, guesses the asset owner, and marks the candidate
  accepted.
- `repositories/store.py` runs the SQL.

## What's in each folder

Everything the app runs is under `src/paper_trail/`, one package per layer.

| Path | Contents |
|---|---|
| `api/` | The REST API. `app.py` builds the app with request logging, CORS, and the routers, and serves the built front end from `FRONTEND_DIR`. `deps.py` holds the one `AppState` per process, the review-key check, and the job handlers. `schemas.py` holds request bodies and response views. `routers/` covers meta, documents, candidates, commitments, links, trail, jobs, translate, and workspace. |
| `services/` | The pipeline's steps. `workspace_service.py` builds the rows and stage counts; `ingestion_service.py` goes from PDF to candidates; `evidence_service.py` from a commitment to ranked, audited links; `corpus_service.py` lists and reads an official site into the corpus; `review_service.py` is the only code that writes human decisions; `metrics_service.py` builds the trail; `gazetteer.py` resolves parcel numbers; `translation.py` is the development-only machine translation. |
| `ml/` | Models and rules. `extraction.py` is the LLM extractor; `judge.py` holds the judge's questions and decision table; `client.py` is the OpenAI SDK client; `embeddings.py` and `rerank.py` are the embedders and the reranker client; `ner.py` (GLiNER) and `nlp.py` (huSpaCy) find entities; `entities.py` parses money, years, and status cues with regular expressions; `matching.py` computes the link score; `accountability.py` holds the audit rules; `lang.py` defines the language profile's shape; `notes.py` writes the notes. |
| `sources/` | Text from outside. `fetch.py` downloads allowlisted pages with redirect and private-address checks and turns HTML or PDF into text; `parsers.py` wraps pypdf and Docling; `pdf.py` gives page-by-page PDF text; `chunking.py` cuts passages; `web_search.py` has the search providers and the allowlist check; `sitemaps.py` reads robots.txt, sitemaps, and feeds; `site_records.py` asks a site's own record search; `document_store.py` finds source PDFs by name. |
| `repositories/` | The database. `store.py` handles records; `mapping.py` turns rows into domain models; `index.py` handles pages, passages, vectors, and hybrid search, including over the corpus; `corpus.py` handles the corpus queue; `db.py` opens one-off connections for maintenance and the worker's role check. |
| `jobs/` | Slow work. `__init__.py` has the job record, `local.py` the in-process runner for development (`JOB_MODE=internal`), and `postgres.py` the Postgres queue and worker loop for production. |
| `domain/` | `models.py` and `enums.py`: plain data with no I/O. |
| `settings.py`, `bootstrap.py` | Every setting ([[Reference]]) and the code that wires one `AppState` from them. |
| `worker.py`, `maintenance.py` | The production job worker and the maintenance CLI. |

The front end lives in `frontend/` at the repository root.

| Path | Contents |
|---|---|
| `frontend/src/pages/workspace-page.tsx` | The page: the two views, the Review stages, and the dialogs. |
| `frontend/src/components/` | The pieces: header, overview, list, detail, source page, match comparison, trail, introduction, tour, and dialogs. `ui/` holds the shadcn/ui components (Base UI). |
| `frontend/src/lib/` | Display wording, row helpers, and the overview's arithmetic. No business rules. |
| `frontend/src/api/` | The typed client and hooks. `openapi.json` and `schema.d.ts` are generated by `make api-types`. |

The other top-level folders support the app.

| Path | Contents |
|---|---|
| `db/` | `sql/` holds the numbered migrations, never edited once released; `alembic/` and `alembic.ini` apply them. See [[Database]]. |
| `deploy/` | `docker/api.Dockerfile` builds the api and worker images; `zakazserver/` has the Compose stack, Caddy, SearXNG, database setup, backup and restore, and the GPU phase script. See [[Deployment]]. |
| `scripts/` | `ops/` has the Postgres integration check and gazetteer seeding; `ml/` has the evaluations, the retrieval benchmark, `finetune/`, and `quantize/`. See [[Models]]. |
| `tests/` | Mirrors `src/`. `fixtures/` holds synthetic data and the example language profiles `hu.json` and `en.json`. |

## What's not in the repository

Some things live elsewhere on purpose:

- `data/` (source PDFs, evaluation sets, downloaded models, caches) stays on
  your machine; git ignores it.
- `.env` files stay local; only the `.env.example` files are committed.
- Deployment data, such as sources, owners' domains, streets, and language
  profiles, lives in the database.
- The documentation is this wiki.

## Next steps

To make a change, read [[Contributing]]. To see these pieces work together at
runtime, read [[How-It-Works]].
