This page explains every machine-learning model Paper Trail uses: what each one does, why it was chosen, where it runs, and how well the most important one (the extraction LLM) performs. It closes with the loop for improving that model. It's for anyone who wants to know how much to trust the machine's suggestions, and for developers who want to swap or retrain a model.

**What you'll learn:** the six model roles, the GPU "phases" in production, how extraction is measured (and the honest caveats), and the fine-tune pipeline.

> [!NOTE]
> No model in Paper Trail makes a decision. Each one proposes, ranks or annotates; a person decides. See [[Accountability-Rules]].

## Which model does what

```mermaid
flowchart LR
    subgraph READING ["Reading a strategy"]
        DOC["Docling or pypdf<br/>PDF to text"] --> LLM["Extraction LLM<br/>proposes commitments"]
    end
    subgraph SEARCHING ["Searching for evidence"]
        EMB["Embedding model<br/>meaning as numbers"] --> RR["Reranker<br/>reads query + passage"]
        RR --> NER["GLiNER + huSpaCy<br/>who, where, when"]
    end
    LLM -.->|"same model, offline"| NOTES["Plain-English notes"]
```

| Role | Production model | Runs on | What it does |
|---|---|---|---|
| Extraction LLM | `unnobatroo/paper-trail-qwen3-4b-instruct-hu-awq` | GPU, Goethe | reads strategy pages, returns commitments with quotes |
| Embeddings | `Qwen/Qwen3-Embedding-0.6B` | GPU, Goethe | turns passages and queries into vectors for similarity search |
| Reranker | `paper-trail/bge-reranker-v2-m3-bf16` | GPU, Goethe | re-scores the top 20 passages against the commitment |
| Entities | GLiNER `urchade/gliner_multi-v2.1` | CPU, worker | finds organisations, streets/squares/parks and dates in a passage |
| Hungarian language | huSpaCy `hu_core_news_lg` 3.8.1 | CPU, worker | lemmas for keyword search ("fákat" → "fa"), plus organisations, places and dates |
| PDF parsing | Docling | CPU (GPU optional), worker | layout, tables and OCR; pypdf is the fallback |

Plus two smaller pieces:

- **Notes.** The extraction LLM also writes the optional plain-English notes on queue items (`maintenance notes generate`). Each is labelled with the model that wrote it.
- **Machine translation (development only).** `POST /api/translate` uses the Hugging Face inference API (`opus-mt-<language>-en`) when `HF_TOKEN` is set. It's disabled in production, where a reviewer must read the source.

Money, years, procurement ids and parcel numbers are **not** found by a model. They're parsed with regular expressions on purpose, because money has to be exact and checkable (`ml/entities.py`).

### The extraction LLM

It's the project's own 4-bit build of `Qwen/Qwen3-4B-Instruct-2507`, quantized with AWQ and calibrated on Hungarian municipal text (see [Quantization](#quantization) below). Small enough for an 8 GB laptop GPU, good enough at following a JSON schema. Every call:

- runs at temperature 0 with a 2,048-token answer budget;
- forces a strict JSON schema with field length limits;
- turns Qwen3's "thinking" mode off (`enable_thinking: false`), or the model spends its whole budget reasoning and answers nothing.

What happens to its answers (receipt check, code grounding, fact-sheet filter, dedupe) is described in [[How-It-Works]].

### Embeddings in development

You don't need a GPU to develop. `EMBED_MODEL` picks the embedder:

| Value | What you get |
|---|---|
| unset | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` via fastembed, local on CPU, ~220 MB download once |
| `openai:<model>` | any OpenAI-compatible `/v1/embeddings` server at `EMBED_BASE_URL` (production) |
| `hashing` | a word-hashing stub for tests: no download, meaningless results |

> [!WARNING]
> The database column holds at most **1024 dimensions**; shorter vectors are zero-padded. Vectors are stored per model name, so switching models means the next search re-embeds everything it reads.

## Serving: Goethe and the GPU phases

In production every GPU model runs behind [Goethe](https://github.com/meshapplied/goethe) (Apache-2.0, built on SGLang): one OpenAI-compatible gateway for `/v1/chat/completions`, `/v1/embeddings` and `/v1/rerank`. The application only speaks those OpenAI-style endpoints, so any compatible server works in development.

The reference server has an **8 GB GPU**, and the LLM doesn't fit next to the two retrieval models. So the GPU runs in one of two **phases** at a time:

```mermaid
stateDiagram-v2
    state "retrieval: embeddings + reranker, about 3.5 GB" as R
    state "extraction: the 4B LLM, about 5 GB" as E
    [*] --> R
    R --> E: goethe-phase.sh extraction
    E --> R: goethe-phase.sh retrieval
```

| Phase | Loaded | Needed for |
|---|---|---|
| `retrieval` | embedding model + reranker | evidence searches |
| `extraction` | the LLM | ingesting a strategy, writing notes |

A job that needs a model the current phase hasn't loaded fails with the model server's error (the queue only retries timeouts and network errors), so switch first and start it again afterwards. One exception: if only the reranker is missing, a search keeps the plain similarity order and says so. Switching is an operator task: [[Deployment]].

Settings that matter, all encoded in `deploy/zakazserver/goethe-phase.sh`:

- Embedding and reranker models load with `--is-embedding` and `--disable-cuda-graph` (saves memory).
- The XLM-RoBERTa cross-encoder also needs `--disable-radix-cache --chunked-prefill-size -1 --attention-backend triton`, or SGLang fails an assertion on token positions.
- Goethe sizes the LLM's memory for text in flight (the KV cache) from `--ctx` only. `--ctx 4096` left about 1,965 tokens and cut JSON answers off; `--ctx 12288 --max-conc 4` gives about 6,100, enough for 3 to 4 pages in flight. That's why production sets `LLM_CONCURRENCY=4` and `LLM_WINDOW=1`.

## Measuring extraction

"Is the model any good?" needs an answer key and a fair test. Three pieces:

**The gold set.** People drafted answer keys for real climate strategies: for each document, page and commitment, a title, a code and a verbatim quote. `scripts/ml/check_gold.py` then keeps only rows whose quote really is on that page of the PDF (whitespace aside), and prints the rest for a person to fix. The current set, `gold-v2`, has **834 rows from 9 strategies**: 7 Hungarian (Budapest districts and Pécs) and 2 English (Leicester, Kensington and Chelsea).

**Train vs holdout.** 3 documents are *train* (allowed for prompt work and fine-tuning), 6 are *holdout* (only ever used for testing, including both English ones). A model that learned one city's layout looks great on train and falls over on holdout, so holdout is the number that counts. The gold files and PDFs live in `data/eval/`, which is gitignored.

**The scorer.** `scripts/ml/eval_extraction.py` runs the extractor exactly as ingestion does (receipts, filters, dedupe) over the gold pages and reports, per document:

| Metric | Question it answers |
|---|---|
| recall | of the gold commitments, how many did a kept answer on the same page match? |
| precision | of the kept answers, how many match some gold row on their page? |
| F1 | the balance of the two |
| kept rate | of everything the model returned, how much survived receipts, filters and dedupe |
| seconds per page | speed with the given concurrency |

Each is averaged per document ("macro"), so one long document doesn't dominate.

### Current numbers

The project's model on `gold-v2`, holdout documents, macro-averaged:

| Version | Recall | Precision | F1 |
|---|---|---|---|
| after PR #24 | 0.871 | 0.935 | 0.902 |
| **current main** (PR #27: stricter form-row and dedupe matching) | **0.866** | **0.929** | **0.896** |

In plain words: on strategies it has never been tuned on, it finds a bit under 9 in 10 of the promises a person marked, and more than 9 in 10 of what it keeps are real promises.

> [!IMPORTANT]
> **Read these numbers honestly.**
> - **The gold set was partly built from the model's own answers.** After the first hand-drafted keys, answers the model gave that the keys had missed were judged, and the real ones were added (159 of the 834 rows). This "pooling" is standard practice in search evaluation (TREC) and makes precision fairer, but it **flatters recall a little**: promises that neither the people nor the model spotted are in nobody's key.
> - **Precision is a floor.** The key may still miss real promises, and then a correct answer counts as junk.
> - Nine documents is a small test. Treat differences of a point or two as noise.

Ideas that lost on holdout and were removed: a second "critic" pass by the same model (holdout recall 0.864 → 0.747 for a small precision gain), and splitting pages into 2,000-character chunks (recall +0.02, but nearly twice the candidates on dense documents).

### The ship gate

`eval_extraction.py --baseline <earlier report>` compares a new run with an old one and exits with an error unless **holdout macro recall goes up** on the same holdout documents. A new model or prompt ships only if it passes.

Retrieval has its own benchmark: `scripts/ml/benchmark_retrieval.py` measures recall and MRR on labelled passages through the real Postgres hybrid index, optionally with the reranker.

## Improving the model: the fine-tune loop

Every confirm and reject in the workspace is a label. The loop turns them into a better model:

```mermaid
flowchart LR
    REV["Reviewer decisions<br/>in the database"] --> DS["build_dataset.py<br/>one example per page"]
    GOLD["checked gold keys<br/>train split only"] --> DS
    DS --> HUB[("private dataset<br/>on Hugging Face")]
    HUB --> LORA["lora_job.py<br/>Hugging Face Job, GPU"]
    LORA --> AWQ["awq_job.py<br/>4-bit quantization"]
    AWQ --> EVAL{"eval_extraction.py<br/>--baseline"}
    EVAL -- "holdout recall up" --> SHIP["load into Goethe"]
    EVAL -- "not better" --> STOP["keep the current model"]
```

1. **`scripts/ml/finetune/build_dataset.py`** builds training examples from the database. The prompt is built by the same function the server uses, so training and serving match:
   - a page with confirmed candidates → those items (with the reviewer's edited title or type);
   - a page where everything was rejected → an empty answer, which teaches the model to say nothing;
   - a page nobody reviewed → skipped (unknown isn't empty);
   - documents passed with `--holdout` never get in; `--gold` adds other cities' checked keys from the train split.
2. **`scripts/ml/finetune/lora_job.py`** runs a LoRA fine-tune (a small add-on to the model's weights) of the base model as a Hugging Face Job: 3 epochs, rank 16, loss on the JSON answer only. Over-long examples are dropped rather than cut. The merged result goes to a **private** repository.
3. **`scripts/ml/quantize/awq_job.py`** quantizes it to 4 bits (below).
4. **`eval_extraction.py --baseline`** decides whether it ships.

```sh
hf jobs uv run --flavor a10g-large --timeout 3h --secrets HF_TOKEN \
  scripts/ml/finetune/lora_job.py Qwen/Qwen3-4B-Instruct-2507 DATASET_REPO OUT_REPO
```

### Quantization

AWQ ("activation-aware weight quantization") stores weights in 4 bits instead of 16, so a 4-billion-parameter model fits on a small GPU, using sample text to decide which weights matter most.

- `scripts/ml/quantize/build_calibration.py` picks 512 long passages of the municipality's own official sources and strategy, so the scales fit the text the model will actually read.
- `scripts/ml/quantize/awq_job.py` runs llm-compressor (pinned in `awq_job.py.lock`) as a Hugging Face Job: W4A16 asymmetric, `lm_head` left in bf16, 256 samples of 512 tokens (512 × 1024 ran out of memory on a 24 GB A10G). The output is uploaded to a **private** repository; making it public is a separate step, after it wins the evaluation.

```sh
hf jobs uv run --flavor a10g-large --timeout 2h --secrets HF_TOKEN \
  scripts/ml/quantize/awq_job.py BASE CALIBRATION_DATASET OUT_REPO
```

## Next

- Load and switch models on the server: [[Deployment]].
- Every model setting: [[Reference]].
- Give the model better labels: [[Reviewing]].
