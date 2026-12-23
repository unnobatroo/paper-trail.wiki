This page describes the models Paper Trail uses: what each one does, where it
runs, how well the extraction model and the judge perform, and how the
extraction model is retrained. Read it to decide how far to trust a suggestion,
or before you swap or retrain a model.

None of these models makes a decision. Each one proposes, ranks, or annotates,
and a person decides; see [[Accountability-Rules]].

## Which model does what

The models fall into two groups, matching the two machine stages in
[[How-It-Works]]: reading a strategy and searching for evidence.

```mermaid
flowchart LR
    subgraph READING ["Reading a strategy"]
        DOC["Docling or pypdf<br/>PDF to text"] --> LLM["Extraction LLM<br/>proposes commitments"]
    end
    subgraph SEARCHING ["Searching for evidence"]
        EMB["Embedding model<br/>meaning as numbers"] --> RR["Reranker<br/>reads query + passage"]
        RR --> JEV["Judge (optional)<br/>TypeSafe's Jev"]
        JEV --> NER["GLiNER (optional)<br/>who, where, when"]
    end
    LLM -.->|"same model, offline"| NOTES["Plain-English notes"]
```

| Role | Model | Runs on | What it does |
|---|---|---|---|
| Extraction LLM | `jismailov/paper-trail-extract-4b` | GPU | Reads strategy pages and returns commitments with quotes. |
| Embeddings | `Qwen/Qwen3-Embedding-0.6B` | GPU, or a smaller model on the CPU | Turns passages and queries into vectors for similarity search. |
| Reranker | `BAAI/bge-reranker-v2-m3` | GPU | Rescores the top 20 passages against the commitment. |
| Judge | TypeSafe's Jev (`jev-1.14.0`) | Hosted API | Answers whether a commitment is checkable, and small questions about each match. |
| Entities | GLiNER `urchade/gliner_multi-v2.1` | CPU | Finds organizations, streets, squares, parks, and dates in a passage. |
| PDF and Office files | pypdf, or Docling | CPU | pypdf is fast. Docling also reads layout, tables, scanned pages, and Office files. |

Keyword search uses Postgres's own stemmer, not a model.

The extraction LLM also writes the optional plain-English notes
(`maintenance notes generate`); each note names the model that wrote it.

Money, years, procurement IDs, and parcel numbers are parsed with regular
expressions (`ml/entities.py`), not models: money must be exact, and anyone
must be able to check how a number was read.

## The extraction LLM

The extraction model is the project's 4-bit build of
`Qwen/Qwen3-4B-Instruct-2507`, quantized with AWQ and calibrated on Hungarian
municipal text. It's published as `jismailov/paper-trail-extract-4b` and fits
on an 8 GB GPU. Project models follow the name `paper-trail-<role>-<size>`, and
each model card names its base model.

Every call runs at temperature 0 with a 2,048-token answer budget and a strict
JSON schema with field length limits. Qwen3's thinking mode is off
(`enable_thinking: false`); otherwise the model spends its budget reasoning and
never answers. [[How-It-Works]] covers what happens to the answers.

## The judge

TypeSafe's Jev is a decision model: it answers typed questions with
probabilities, and code makes the decision. Paper Trail asks it two kinds of
question, worded in `ml/judge.py`:

- Before a commitment's first search: "Does the commitment name something the
  district would do, build, fund, or organize?" Paper Trail searches unless
  the answer is below 0.3.
- For each passage a search keeps: same project or place, work reported done, a
  decision or contract recorded, only a plan. A table in code turns the answers
  into a relationship; a passage that names a sum is found by code, not asked.

Measured results on Józsefváros data, labeled by an AI model:

| Question | Result |
|---|---|
| Checkable (90 items, 30 held out) | Keeps 48 of 50 checkable commitments and skips 28 of 40 that aren't. Held out: 17 of 17 and 10 of 13. |
| Matches (146 commitment-passage pairs) | Of the matches it keeps, 94% are useful, against 63% with the reranker alone. When it calls a source evidence, it's right 73% of the time, against 42%. |

The judge also reads the city's own progress reports in full. On 28 Józsefváros
commitments that the reports show progress on, search alone found the right
passage for 10, and asking the judge about every passage found it for 19. The
labels are an AI model's too. See
[[The city's own progress reports|How-It-Works#the-citys-own-progress-reports]].

The judge reads the strategy's own words, not the extractor's summary, because
that's what it was measured on. Without `TYPESAFE_API_KEY`, or when the API
can't be reached, every commitment is searched and the rules suggest the
relationship. A failed call is never treated as a "no."

## Embeddings in development

Development doesn't need a GPU. `EMBED_MODEL` selects the embedder:

| Value | What you get |
|---|---|
| Unset | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` on the CPU through fastembed, a one-time 220 MB download. |
| `openai:<model>` | Any OpenAI-compatible `/v1/embeddings` server at `EMBED_BASE_URL`. |
| `model2vec:<repo>` | A [model2vec](https://minish.ai/packages/model2vec/introduction/) static model, such as `minishlab/potion-multilingual-128M`. No GPU or server; a one-time 510 MB download. |
| `hashing` | A word-hashing stub for tests. Results are meaningless. |

On the evidence benchmark, model2vec finds fewer correct passages in the top
five than MiniLM (recall 0.27 against 0.34; Qwen3 on a GPU reaches about 0.51)
but more in the top 20 (0.62 against 0.55). The top 20 is what hybrid search
and the reranker work from, so model2vec is a reasonable choice without a GPU.

The vector column holds up to 1,024 dimensions, and shorter vectors are padded.
Vectors are stored per model, so after a switch, the next search re-embeds what
it reads.

## Where the models run

No model server is running today, and the repository has no tested setup for
one. The app works with any server that speaks the OpenAI-style API, such as
vLLM. Point `LLM_BASE_URL`, `EMBED_BASE_URL`, and `RERANK_BASE_URL` at yours; see
[[Reference]].

- To read strategies, you need the LLM. A 4-bit model of this size fits on an 8 GB
  GPU, but not beside the embedder and the reranker.
- To search for evidence, you need only an embedder, and a small one runs on
  your CPU. Without a reranker, matches are ranked by text similarity, and the
  app says so.

If a model can't be reached, the job fails and says why. The reranker is the
exception: the search goes on without it.

## Measuring extraction

Three pieces make a fair test: an answer key, a split between tuning and
testing documents, and a scorer.

- The gold set lists, for each document and page, the commitments on it with a
  title, a code, and a verbatim quote. `scripts/ml/check_gold.py` keeps only
  rows whose quote is on that page. The current set, `gold-v2`, has 834 rows
  from 9 strategies: 7 Hungarian (Budapest districts and Pécs) and 2 English
  (Leicester, and Kensington and Chelsea).
- Three documents are for training and prompt work; the other six, including
  both English ones, are holdout and used only for testing. The gold files
  are lost, so the scores below can't be repeated until the strategies are
  labeled again. New ones belong in a private Hugging Face dataset, which
  `make gold-push` and `make gold-pull` keep in sync.
- `scripts/ml/eval_extraction.py` runs the extractor exactly as ingestion does
  and reports, per document, recall, precision, F1, the share of answers kept,
  and seconds per page. Scores are averaged per document (macro), so one long
  document can't dominate.

### Current results

On `gold-v2` holdout documents, macro-averaged:

| Version | Recall | Precision | F1 |
|---|---|---|---|
| Earlier version | 0.871 | 0.935 | 0.902 |
| Current (stricter matching of form rows and duplicates) | 0.866 | 0.929 | 0.896 |

On strategies it was never tuned on, the model finds nearly 9 of 10 promises a
person marked, and more than 9 of 10 of its answers are real promises.

These results have caveats:

- 159 of the 834 gold rows came from reviewing the model's own answers that the
  first keys missed. This pooling is standard in search evaluation and makes
  precision fairer, but it flatters recall slightly.
- Precision is a floor: the key can still miss real promises, which count
  against correct answers.
- Nine documents is a small test. Treat a difference of one or two points as
  noise.

Two ideas lost on holdout and were removed: a second critic pass (recall fell
from 0.864 to 0.747) and 2,000-character page chunks (recall up 0.02, but
nearly twice the candidates on dense documents).

### Independent checks

The gold set was also used for tuning, so these checks use other documents.
They score pages: a page counts as found when the extractor keeps at least one
candidate on it.

| Check | Result |
|---|---|
| Three unseen Hungarian towns (Bodajk, Kisbér–Bábolna, Túrkeve), 20 random pages each, labeled before seeing model output | Found all 9 commitment pages; 9 of the 15 flagged pages were real (precision 0.60). With so few pages, recall ranges from 0.70 to 1.00 and precision from 0.36 to 0.80. |
| Exclusion rule in the prompt, four other towns (73 pages) | Precision rose from 0.51 to 0.71 and recall fell from 0.86 to 0.81. Tuned on the same pages, so it shows direction only. |
| National targets from [Climate Policy Radar](https://huggingface.co/datasets/ClimatePolicyRadar/national-climate-targets), 900 passages | F1 0.59 against 0.76 for the rule "a year and a number, or *net zero*." The extractor is tuned on municipal action items and often misses plain national pledges. 1,710 passages stay locked as an unscored test set. |
| Layout rule, 156 labeled pages | "Two or more measure-sheet labels" found 0.72 of commitment pages at precision 0.97; the extractor found 0.91 at 0.71. Works only on that template. |

### The page prefilter

`PAGE_PREFILTER` puts a logistic regression in front of the LLM. It reads a few
counts per page, such as measure-sheet labels, deadlines, costs, codes, and the
share of digits, and needs no GPU. Its model file carries its own patterns and
weights, so another language is another file. On seven Hungarian strategies, it
keeps 28% of pages, so the LLM makes about 72% fewer calls.

Tested one town at a time (trained on six, tested on the seventh), on 216
labeled pages:

| Setup | Precision | Recall | F1 | Pages the LLM reads |
|---|---|---|---|---|
| LLM alone | 0.63 | 0.88 | 0.74 | 100% |
| Prefilter, then LLM | 0.87 | 0.77 | 0.82 | 25% |

False alarms drop from 22 to 5, and missed pages rise from 5 to 10. The sample
is small, and the gap hasn't been tested for significance. The prefilter is off
by default and was built for Hungarian municipal strategies from one national
program.

A fine-tuned mDeBERTa detector (`scripts/ml/train_detector.py`) scored F1 0.86
on the national English passages but no better than cheap methods on
Hungarian pages (about 0.7 on 91 pages), and it needs a GPU, so it isn't used.

### Speed

A 175-page Hungarian strategy on an 8 GB RTX 4060 laptop, with vLLM, one page
per request, and four requests in flight, took 828 seconds to extract (4.7
seconds per page) plus 115 seconds to parse. Two runs found 739 and 711
candidates, so expect small differences between runs even at temperature 0.

### The ship gate

`eval_extraction.py --baseline <earlier report>` compares a run with an earlier
one and fails unless holdout macro recall improves on the same documents. A new
model or prompt ships only if it passes. Retrieval has its own benchmark,
`scripts/ml/benchmark_retrieval.py`, which measures recall, MRR, and nDCG
through the real Postgres index, with or without the reranker.

## Improve the extraction model

Every confirm and reject in the app is a label. This loop turns the labels into
a better model:

```mermaid
flowchart LR
    REV["Reviewer decisions<br/>in the database"] --> DS["build_dataset.py<br/>one example per page"]
    GOLD["checked gold keys<br/>train split only"] --> DS
    DS --> HUB[("private dataset<br/>on Hugging Face")]
    HUB --> LORA["lora_job.py<br/>Hugging Face Job, GPU"]
    LORA --> AWQ["awq_job.py<br/>4-bit quantization"]
    AWQ --> EVAL{"eval_extraction.py<br/>--baseline"}
    EVAL -- "holdout recall up" --> SHIP["use the new model"]
    EVAL -- "not better" --> STOP["keep the current model"]
```

1. `scripts/ml/finetune/build_dataset.py` builds examples from the database,
   with the same prompt function the server uses. A page with confirmed
   candidates becomes those items, with the reviewer's edits. A page where
   everything was rejected becomes an empty answer. Unreviewed pages are
   skipped. `--holdout` documents never get in; `--gold` adds checked keys from
   the train split.
2. `scripts/ml/finetune/lora_job.py` runs a LoRA fine-tune as a Hugging Face
   Job: 3 epochs at rank 16, with the loss on the JSON answer only. The merged
   model goes to a private repository.

   ```sh
   hf jobs uv run --flavor a10g-large --timeout 3h --secrets HF_TOKEN \
     scripts/ml/finetune/lora_job.py Qwen/Qwen3-4B-Instruct-2507 DATASET_REPO OUT_REPO
   ```

3. Quantize the result, as described in the next section.
4. Run `eval_extraction.py --baseline`. The model ships only if it passes.

### Quantization

AWQ stores weights in 4 bits instead of 16, which is how a 4-billion-parameter
model fits on a small GPU. It uses sample text to find the weights that matter
most, so the sample must look like what the model reads.
`scripts/ml/quantize/build_calibration.py` picks 512 long passages from the
municipality's own sources and strategy.

`scripts/ml/quantize/awq_job.py` runs llm-compressor (pinned in
`awq_job.py.lock`) as a Hugging Face Job: W4A16 asymmetric, `lm_head` kept in
bf16, calibrated on 256 samples of 512 tokens (512 samples of 1,024 tokens ran
out of memory on a 24 GB A10G). The output stays private until it wins the
evaluation.

```sh
hf jobs uv run --flavor a10g-large --timeout 2h --secrets HF_TOKEN \
  scripts/ml/quantize/awq_job.py BASE CALIBRATION_DATASET OUT_REPO
```

## Next steps

For every model setting, see [[Reference]].
