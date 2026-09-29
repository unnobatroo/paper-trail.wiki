# API Reference

The FastAPI service (`src/paper_trail/api/`) exposes the whole review
workflow as REST. Interactive docs live at `/docs` on a running instance;
this page is the stable reference.

```bash
uv run uvicorn paper_trail.api.app:app --app-dir src   # http://localhost:8000
```

All domain objects serialize as their pydantic models; enums as their
string values (`"unreviewed"`, `"accepted"`, `"direct_implementation"`, …).

## Conventions

- `GET` reads are synchronous. `POST` decisions are synchronous.
- **Long work returns a job**: `202 Accepted` with `{id, status, …}`;
  poll `GET /api/jobs/{id}` until `status` is `done` or `failed`.
- Unknown ids → `404`. Invalid enum values → `422` (pydantic).

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant J as JobRunner
    participant DB as Store

    C->>A: POST /api/commitments/{id}/find-evidence
    A->>J: submit(background task)
    A-->>C: 202 {job_id}
    J->>DB: pipeline writes evidence + links
    loop until done
        C->>A: GET /api/jobs/{job_id}
        A-->>C: {status: running, progress: "Indexing page 4/12…"}
    end
    A-->>C: {status: done, result: {links: 5, warnings: []}}
    C->>A: GET /api/links?status=unreviewed
```

## Meta

| Method & path | Returns |
|---|---|
| `GET /healthz` | `{ok: true}` |
| `GET /api/meta` | `{storage, embed_model, reranker, search_provider, llm_extraction, translation}` |

## Documents

| Method & path | Body | Returns |
|---|---|---|
| `GET /api/documents` | — | `SourceDocument[]` |
| `POST /api/documents/ingest` | `{name, title, publisher, url}` | `202 → Job` (`{document_id, candidates}` in result) — `name` is a file in the document store |

## Candidates (step 1)

| Method & path | Body | Returns |
|---|---|---|
| `GET /api/candidates?status=` | `status` ∈ `unreviewed\|accepted\|rejected` | `PolicyCandidate[]` |
| `POST /api/candidates/{id}/accept` | `{kind?, title?, parent_id?}` (all optional → suggested values) | `{commitment_id}` |
| `POST /api/candidates/{id}/reject` | — | `{ok: true}` |
| `POST /api/candidates/bulk` | `{accept: [ids], reject: [ids], reject_rest: bool}` | `{accepted, rejected}` |

## Commitments & evidence discovery (step 2)

| Method & path | Body | Returns |
|---|---|---|
| `GET /api/commitments` | — | `Commitment[]` |
| `POST /api/commitments/{id}/find-evidence` | — | `202 → Job` (`{links, warnings}` in result) |

## Links (step 2 review)

`GET /api/links` returns a **joined view** — everything a reviewer needs
in one response:

```json
{
  "link":        { "id", "score", "suggested_relationship", "reasons", … },
  "evidence":    { "url", "title", "snippet", "status_hint", "status_excerpt", … },
  "budgets":     [ { "kind", "amount_huf", "amount_raw", "fiscal_year" } ]
}
```

| Method & path | Body | Returns |
|---|---|---|
| `GET /api/links?status=&commitment_id=` | filters, both optional | `LinkView[]` |
| `POST /api/links/{id}/decide` | `{decision: "accept"\|"reject", relationship?}` | `{ok: true}` |
| `POST /api/links/bulk` | `{accept: [ids], relationships: {id: rel}, reject: [ids]}` | `{accepted, rejected}` |

## Paper trail (step 3)

| Method & path | Returns |
|---|---|
| `GET /api/trail` | `TrailRowView[]` — commitment + accepted evidence + relationships + budgets + best status + explicit gaps |

## Jobs

| Method & path | Returns |
|---|---|
| `GET /api/jobs/{id}` | `{id, kind, status: queued\|running\|done\|failed, progress, result, error, created_at}` — `404` for unknown ids |

## Translation

| Method & path | Body | Returns |
|---|---|---|
| `POST /api/translate` | `{texts: [str]}` | `{translations: [str\|null], disclaimer}` — `503` when `HF_TOKEN` is unset |

## CORS

`PAPER_TRAIL_API_ORIGINS` (comma-separated) controls `Access-Control-
Allow-Origin`. Default `http://localhost:3000` (the dev frontend).
