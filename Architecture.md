# Architecture

How Paper Trail is put together. No prior knowledge assumed — read this
before reading the code.

## System context

```mermaid
flowchart TB
    REV["👤 Reviewer"]

    subgraph PaperTrail["Paper Trail"]
        UI["Streamlit UI<br/>(app.py + presentation/)"]
        API["FastAPI service<br/>(api/ routers + jobs)"]
        BOOT["bootstrap.build_state()"]
        SVC["Services<br/>ingestion · evidence · review · metrics · translation"]
        ML["ML layer<br/>embeddings · rerank · extraction · entities · matching"]
        SRC["Sources<br/>pdf · fetch · web_search · official registry"]
        REPO["Repositories<br/>domain rows (store) · caches (cache / supabase_index)"]
    end

    subgraph External["External services"]
        SB[("Supabase<br/>Postgres + pgvector + Storage")]
        SQ[("SQLite file<br/>(local / tests)")]
        WEB["Official municipal sites<br/>jozsefvaros.hu · rev8.hu · budapest.hu"]
        HF["Jina AI / Hugging Face<br/>(optional hosted inference)"]
    end

    REV --> UI
    REV --> API
    UI --> BOOT
    API --> BOOT
    BOOT --> SVC
    SVC --> ML
    SVC --> REPO
    SVC --> SRC
    REPO --> SB
    REPO --> SQ
    SRC --> WEB
    ML --> HF
```

Two front doors — the Streamlit UI (dev/demo) and the FastAPI service
(production surface for the web frontend) — share **one wiring path**,
`bootstrap.build_state(settings)`. All business logic lives below it.

## The core design idea: small interfaces, swappable backends

Every external concern hides behind a small abstract base class. The
pipeline never knows which implementation is underneath — which is why
the whole test suite runs offline with stub providers.

```mermaid
classDiagram
    class EmbeddingProvider {
        <<interface>>
        +embed(texts)
    }
    class FastEmbedProvider
    class SentenceTransformerProvider
    class JinaEmbeddingProvider
    class HashingProvider
    EmbeddingProvider <|.. FastEmbedProvider : local ONNX, default
    EmbeddingProvider <|.. SentenceTransformerProvider : GPU runs
    EmbeddingProvider <|.. JinaEmbeddingProvider : hosted API
    EmbeddingProvider <|.. HashingProvider : offline stub

    class Reranker {
        <<interface>>
        +score(query, passages)
    }
    class FastembedReranker
    class SentenceTransformerReranker
    class JinaReranker
    Reranker <|.. FastembedReranker
    Reranker <|.. SentenceTransformerReranker
    Reranker <|.. JinaReranker

    class Extractor {
        <<interface>>
        +extract(pages)
    }
    class RuleBasedExtractor
    class LLMExtractor
    Extractor <|.. RuleBasedExtractor : default, offline
    Extractor <|.. LLMExtractor : OpenAI-compatible endpoint

    class SearchProvider {
        <<interface>>
        +search(query, max_results)
    }
    class DdgSearch
    class FixtureSearch
    SearchProvider <|.. DdgSearch : live DuckDuckGo
    SearchProvider <|.. FixtureSearch : offline replay

    class PageStore {
        <<interface>>
        +get(url)
        +put(page)
    }
    class FilePageStore
    class SupabasePageStore
    PageStore <|.. FilePageStore : data/processed/fetched/
    PageStore <|.. SupabasePageStore : Postgres pages table

    class VectorIndex {
        <<interface>>
        +get(page, model, chunk_size)
        +put(page, model, chunk_size, pairs)
        +match(query, model, chunk_size, pages, k)
    }
    class FileVectorIndex
    class SupabaseVectorIndex
    VectorIndex <|.. FileVectorIndex : JSON cache files
    VectorIndex <|.. SupabaseVectorIndex : pgvector match_chunks RPC

    class DocumentStore {
        <<interface>>
        +read(name)
        +write(name, data)
    }
    class LocalDocumentStore
    class StorageDocumentStore
    DocumentStore <|.. LocalDocumentStore : data/source_documents/
    DocumentStore <|.. StorageDocumentStore : Supabase Storage bucket
```

Provider selection is environment-driven — see [[Machine-Learning]] for
the exact mapping.

## Wiring

```mermaid
sequenceDiagram
    participant ST as Streamlit / FastAPI
    participant BOOT as bootstrap.build_state
    participant CFG as Settings (env / .env)
    participant REPO as Repositories
    participant SVC as Services

    ST->>BOOT: build_state(load())
    BOOT->>CFG: read env vars + .env
    alt SUPABASE_URL + SUPABASE_KEY set
        BOOT->>REPO: Supabase repos + page/vector stores + StorageDocumentStore
    else local / offline
        BOOT->>REPO: SQLite repos + FilePageStore + FileVectorIndex + LocalDocumentStore
    end
    BOOT->>SVC: wire services + providers
    BOOT-->>ST: AppState (settings, repos, services, docs)
```

A deliberate constraint follows: **repositories hold no live
connections**. SQLite repos keep a *path* and open a connection per
operation (sqlite3 objects are bound to the thread that created them);
the Supabase pieces hold a stateless HTTP client. Cached app state is
therefore safe inside Streamlit's `@st.cache_resource`, FastAPI's
`@lru_cache`, and background job threads alike.

## Where the work happens

| Concern | Module | Responsibility |
|---|---|---|
| Domain types | `domain/models.py`, `domain/enums.py` | pydantic models; the enums are the honesty contract |
| Ingestion | `services/ingestion_service.py` | PDF → verified candidates |
| Evidence | `services/evidence_service.py` | commitment → ranked links ([[Ranking-Pipeline]]) |
| Review | `services/review_service.py` | the only path from pipeline output to the record |
| Metrics | `services/metrics_service.py` | trail rollups + gap detection |
| Retrieval math | `ml/embeddings.py` · `ml/rerank.py` · `ml/matching.py` | vectors, cross-encoder, weighted score |
| Parsing | `ml/extraction.py` · `ml/entities.py` | candidates; orgs / locations / dates / money / status |
| I/O | `sources/` | PDF, HTTP fetch (trafilatura), allowlisted search, storage |
| API | `api/` | FastAPI routers + durable job queue |

## Long-running work

Evidence discovery takes minutes (dozens of fetches + embeddings). In the
API it runs as a **background job** — the client polls
`GET /api/jobs/{id}` for progress lines. With Supabase configured, a job
is a row in the `jobs` table (migration 003): any API worker can claim a
queued job via an atomic conditional update, a unique index on the
payload hash collapses double-submits into the in-flight job, and a
sweeper marks claims that stop updating as failed. Without Supabase a
bounded in-process runner takes over — dev/test only.

## Deliberate non-features

- **No auto-acceptance anywhere.** The review services are the only
  writers of `review_status`.
- **No silent truncation.** Documents are chunked in full; the single
  emergency bound truncates *and* leaves a visible warning.
- **No inferred status.** Status comes from cue phrases quoted in the
  matched excerpt — never from dates or plausibility.
- **The heuristic parsers stay custom.** Entity/money/status extraction
  and the rule-based document parser *are* the product's honesty rules.
  Generic NER or an LLM would weaken provenance; the LLM extractor exists
  as an option, with verbatim excerpt verification.
