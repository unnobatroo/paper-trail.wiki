Where things live in the repository.

```
src/paper_trail/          the backend package
  api/                    FastAPI app, routers, request/response schemas, dev job runner
  domain/                 models, enums, job record: no I/O
  services/               ingestion, evidence search, review, metrics, gazetteer
  ml/                     embeddings, extraction, rerank, retrieval fusion, language profiles,
                          accountability rules, deterministic entity parsing
  sources/                fetching, parsers, chunking, search providers, sitemaps
  repositories/
    ports.py              storage interfaces every backend implements
    mapping.py            rows -> domain models
    indexing.py           shared vector and lexical helpers
    sqlite/               offline/dev backend: schema, store, file caches
    postgres/             production backend: store, vector index, job queue
  infrastructure/         settings
  bootstrap.py            wires one AppState from settings
  worker.py               production job worker
  maintenance.py          reset, rerun, source registry
db/
  sql/                    numbered SQL migrations (immutable once released)
  alembic/, alembic.ini   applies them
deploy/
  docker/                 api/worker and web images (+ their dockerignore)
  zakazserver/            compose stack, caddy, searxng, db init, backup/restore, gpu phases
scripts/
  ops/                    import, postgres check, gazetteer seed, openapi export
  ml/                     extraction eval, retrieval benchmark, quantization job
tests/                    mirrors src: api, infrastructure, ml, repositories, services,
                          sources, scripts; fixtures/ holds synthetic test data only
web/                      Next.js frontend
  src/app                 the workspace page (old routes redirect)
  src/components          workspace, detail panels, shared and ui primitives
  src/lib                 api client, generated api-schema.ts, labels, hooks, workspace rows
  openapi.json            schema snapshot the TypeScript types come from
```

Not in the repository: `data/` (local documents, SQLite, caches),
`.env` files, `.agent-vault/` (private notes). Deployment data such as
the source registry and the gazetteer lives in the database.
