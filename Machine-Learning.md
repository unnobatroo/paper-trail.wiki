# Machine Learning

What models Paper Trail uses, where, and how to swap them. The guiding
principle: **ML ranks and proposes; rules verify; humans decide.**

## Model inventory

| Role | Default | Alternatives | Selected by |
|---|---|---|---|
| Embeddings | `intfloat/multilingual-e5-large` (local ONNX, 1024-dim) | `jina` → jina-embeddings-v3 (hosted), `hashing` (offline stub), any fastembed model | `PAPER_TRAIL_EMBED_MODEL` |
| Reranker | `BAAI/bge-reranker-v2-m3` (cross-encoder) | `jina` → jina-reranker-v2-base-multilingual, `none`, any fastembed/ST model | `PAPER_TRAIL_RERANKER` |
| Extraction | `RuleBasedExtractor` (no model) | `LLMExtractor` — any OpenAI-compatible endpoint | `PAPER_TRAIL_LLM_*` |
| Translation | `Helsinki-NLP/opus-mt-hu-en` via HF Inference | — | `HF_TOKEN` |

All defaults are open-source models. Hosted APIs (Jina, HF) are optional
conveniences behind the same interfaces, never requirements.

## Provider selection

```mermaid
flowchart TD
    E["PAPER_TRAIL_EMBED_MODEL"] --> E1{value}
    E1 -->|"hashing"| H1["HashingProvider<br/>384-dim token-hash stub<br/>tests only"]
    E1 -->|"jina"| H2["JinaEmbeddingProvider<br/>hosted API, needs JINA_API_KEY"]
    E1 -->|model name / unset| H3["FastEmbedProvider<br/>local ONNX via fastembed"]

    R["PAPER_TRAIL_RERANKER"] --> R1{value}
    R1 -->|"none"| K1["no reranker — embedding order kept<br/>+ visible warning"]
    R1 -->|"jina"| K2["JinaReranker (hosted)"]
    R1 -->|fastembed-supported name| K3["FastembedReranker (local ONNX)"]
    R1 -->|other model name| K4["SentenceTransformerReranker<br/>(needs ml extra / torch)"]
    K3 -.->|load fails| K5["fallback: jina-reranker-v2-base-multilingual"]
    K4 -.->|load fails| K5

    L["PAPER_TRAIL_LLM_BASE_URL + _MODEL"] --> L1{set?}
    L1 -->|yes| X1["LLMExtractor — 4-page windows,<br/>JSON output, verbatim re-verification"]
    L1 -->|no / default| X2["RuleBasedExtractor — parses this<br/>document's own structure, offline"]
```

## Embeddings — why multilingual-e5-large

The corpus is Hungarian with occasional English; the retrieval stage needs
one decent multilingual dense retriever, not a zoo. e5-large (1024 dims)
runs on CPU via ONNX/fastembed — no GPU, no torch. On Postgres, vectors
are right-padded to `vector(1024)` so any provider fits the column —
zero-padding is cosine-neutral — and `embed_model` prevents mixing spaces.

## Reranking — why a cross-encoder second stage

A bi-encoder (embedding) compares vectors computed *separately* — fast but
coarse. A cross-encoder reads query + passage *together* — accurate but
O(n) expensive. Two-stage retrieval gets both: cheap cosine narrows
thousands of chunks to 20, the cross-encoder reorders those 20. On the
project benchmark (8 commitments × 91 passages × 89 labelled pairs) this
beat windowed retrieval by ~2.7× on recall@5. A trained relationship
classifier was evaluated and rejected — the transparent heuristic rules
stay.

## Extraction — rules first, LLM optional

`RuleBasedExtractor` (default) parses the strategy's *own* layout:

- `Stratégiai cél:` / `Tematikus cél:` headers → **objectives**
- `Intézkedés kódja A1.1.1` measure cards → **measures** (with the
  responsible-org and timeframe lines that follow the code)
- dated numeric sentences (`…2030…%…`) → **targets**, but only inside the
  action-plan region and only when the sentence states intent (a Hungarian
  intent lexicon) — the situation-analysis chapters are full of statistics
  with the same shape

`LLMExtractor` posts 4-page windows to any OpenAI-compatible
`/chat/completions` endpoint (`Ollama`, `vLLM`, `HF TGI`, hosted APIs)
asking for JSON items. Whatever it returns is **re-verified
deterministically**: the claimed excerpt must appear verbatim on the
claimed page, or `excerpt_on_page` is flagged false for the reviewer.

## Entity, money and status parsing — deterministic only

`ml/entities.py` uses gazetteers and patterns, not models:

- **organisations** — Hungarian institutional suffixes (Zrt., Önkormányzat,
  "…iroda") plus a domain gazetteer (RÉV8, Józsefváros…)
- **locations** — street/district name patterns and gazetteer
- **dates** — Hungarian date forms and bare years
- **money** — explicit currency mentions (Ft, millió Ft, M Ft, mrd Ft)
  normalized to HUF, each typed by neighbouring cue words as
  `estimated_cost` / `approved_allocation` / `reported_expenditure`
- **status** — cue phrases quoted from the matched excerpt map to
  announced → planned → in_preparation → in_implementation → completed,
  or `budget_evidence` / `background_only` / `unknown`

Everything carries the verbatim source span; there is no confidence
invention and no gap-filling.

## Translation

Optional HU→EN via Helsinki-NLP `opus-mt-hu-en` on the HF Inference API.
Output is always labelled *automatic machine translation — for
orientation only*; Hungarian source text remains authoritative.
