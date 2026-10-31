This page is a map of the repository: what each folder and package is for, and how the layers of the code depend on each other. It's for developers finding their way around before a first change. If you haven't run the app yet, [[Getting-Started]] comes first.

**What you'll learn:** where each kind of code lives, the one rule about which layer may import which, and where a request goes when you click Confirm.

## The layers

```mermaid
flowchart TD
    UI["ui/<br/>NiceGUI workspace"] --> API["api/<br/>FastAPI routers, schemas"]
    API --> SVC["services/<br/>ingestion, evidence, review, trail"]
    SVC --> ML["ml/<br/>models, extraction, audit rules"]
    SVC --> SRC["sources/<br/>fetch, parse, chunk, search"]
    SVC --> REPO["repositories/<br/>Postgres store, index"]
    API --> JOBS["jobs/<br/>job record, runners, queue"]
    JOBS --> REPO
    REPO --> SRC
    ML --> DOM["domain/<br/>models and enums, no I/O"]
    SRC --> DOM
    REPO --> DOM
    BOOT["bootstrap.py<br/>builds everything from settings"] -.-> SVC
```

Arrows point from a package to what it imports. The rule: **imports only go down.** `domain/` imports nothing of ours; nothing below `api/` knows a web framework exists; the workspace (`ui/`) never touches services or the database directly. It calls the API's own router functions in-process, so a rule like "a candidate needs a verified receipt" lives in exactly one place.

`bootstrap.py` is the one place that reads settings and wires concrete pieces together (which embedder, which parser, which search provider) into an `AppState`. The API, the worker, scripts and tests all start from it.

## Following one click

What happens when a reviewer presses **c** on a candidate:

1. `ui/pages.py`: the key handler calls `Workspace.confirm()`.
2. `ui/actions.py`: `accept()` checks the review key, then calls the API's router function directly.
3. `api/routers/candidates.py`: `accept()` turns errors into `404` or `422`.
4. `services/review_service.py`: `accept_candidate()` checks the receipt, creates the commitment, guesses the asset owner and marks the candidate accepted.
5. `repositories/store.py`: the SQL.

## The tree

```text
src/paper_trail/
  ui/                 the review workspace (NiceGUI)
    main.py           the ASGI app: the FastAPI app + the NiceGUI pages, one process
    pages.py          the workspace page: table, detail pane, dialogs, shortcuts
    workspace.py      row model and all UI wording (stages, labels), no NiceGUI
    actions.py        what the UI reads and does, through the API's router functions
  api/                REST API (FastAPI)
    app.py            app factory, request logging, CORS, routers
    deps.py           one AppState per process, the review-key check, job handlers
    schemas.py        request bodies and joined response views
    routers/          meta, documents, candidates, commitments, links, trail, jobs, translate
  services/           the pipeline's steps
    ingestion_service.py   PDF -> pages -> candidates
    evidence_service.py    commitment -> sources -> ranked, audited links
    review_service.py      the only code that writes human decisions
    metrics_service.py     the trail: status, money, findings, gaps
    gazetteer.py           parcel numbers -> street names
    translation.py         optional machine translation (development)
  ml/                 everything model- or rule-shaped
    extraction.py     the LLM extractor: prompt, schema, receipts, filters, dedupe
    client.py         OpenAI SDK client + one JSON-schema call helper
    embeddings.py     local fastembed, OpenAI-compatible server, hashing stub
    rerank.py         cross-encoder client for any /rerank server
    ner.py            GLiNER entities (organisations, places, dates)
    nlp.py            huSpaCy lemmas and entities
    entities.py       money, years and status cues (regular expressions, on purpose)
    matching.py       the link score and relationship hint
    accountability.py the audit rules: polarity, maintenance, ids, parcels, owner, money
    lang.py           the language profile's shape (the data lives in the database)
    notes.py          plain-English notes written by the LLM
  sources/            getting text from the outside world
    fetch.py          allowlisted download, redirect and private-address checks, HTML/PDF to text
    parsers.py        pypdf and Docling parsers
    pdf.py            plain page-by-page PDF text (pypdf), shared by the parser and scripts
    chunking.py       structure-aware passages
    web_search.py     SearXNG, DuckDuckGo and fixture search providers, the allowlist check
    sitemaps.py       bounded sitemap and feed discovery
    document_store.py source PDFs by name, from a plain folder
  repositories/       the database
    store.py          records: documents, candidates, commitments, evidence, links, money...
    mapping.py        database rows -> domain models
    index.py          pages, passages and their vectors, hybrid search
    db.py             a plain one-off connection (maintenance, worker role check)
  jobs/               slow work: the job record, the in-process runner (dev, JOB_MODE=internal)
                      in local.py, the Postgres queue and worker loop (prod) in postgres.py
  domain/             models.py, enums.py: plain data, no I/O
  settings.py         every setting ([[Reference]])
  bootstrap.py        wires one AppState from settings
  worker.py           the production job worker
  maintenance.py      reset, rerun, source registry, profiles, notes
db/
  sql/                numbered SQL migrations (never edited once released)
  alembic/, alembic.ini   applies them ([[Database]])
deploy/
  docker/             the api and worker images
  zakazserver/        Compose stack, Caddy, SearXNG, database init, backup/restore, GPU phases
scripts/
  ops/                Postgres integration check, gazetteer seeding
  ml/                 extraction evaluation, gold check, retrieval benchmark,
                      finetune/ (dataset, LoRA job), quantize/ (calibration, AWQ job)
tests/                mirrors src/: api, jobs, ml, repositories, scripts, services,
                      sources, ui, plus test_settings.py. fixtures/ holds synthetic data
                      and the example language profiles (hu.json, en.json)
```

## Not in the repository

| What | Where it lives instead |
|---|---|
| `data/` (source PDFs, evaluation sets, model downloads, caches) | your machine; gitignored |
| `.env` files | your machine or server; gitignored, only `.env.example` files are committed |
| deployment data: sources, owners' domains, streets, language profiles | the database |
| documentation | this wiki |

## Next

- Make a change: [[Contributing]].
- How the pieces work together: [[How-It-Works]].
