All inference runs on the server's GPU through
[Goethe](https://github.com/meshapplied/goethe) (Apache-2.0, SGLang-based),
one OpenAI-compatible gateway for `/v1/embeddings`, `/v1/rerank` and
`/v1/chat/completions`. The application only knows OpenAI-style HTTP
endpoints, so any compatible server works in development.

## Models in use

| Role | Model | VRAM | Why |
|---|---|---|---|
| Embeddings | `Qwen/Qwen3-Embedding-0.6B` | ~1.7 GB | multilingual, 1024 dimensions (the pgvector width), Apache-2.0 |
| Reranker | `paper-trail/bge-reranker-v2-m3-bf16` | ~1.8 GB | our bf16 conversion of the fp32 `BAAI/bge-reranker-v2-m3` (Apache-2.0); fp32 did not fit next to the embedder |
| Extraction | `unnobatroo/paper-trail-qwen3-4b-instruct-hu-awq` | ~5 GB | our 4-bit AWQ of `Qwen/Qwen3-4B-Instruct-2507`, calibrated on Hungarian municipal text |

Rejected: `BAAI/bge-m3` ships only `.bin` weights, which Goethe refuses;
`Qwen/Qwen3-Reranker-0.6B` loaded but returned identical scores for every
passage.

## Installing Goethe

Use the signed release installer at a pinned version, without letting it
touch the driver:

```sh
GOETHE_INSTALL_DRIVER=0 GOETHE_INSTALL_DEPS=1 bash install.sh   # from the v0.1.5 release assets
~/.goethe/bin/uv cache clean     # the uv cache duplicates the whole ~8.5 GB environment
goethe up
goethe install --model Qwen/Qwen3-Embedding-0.6B --yes
```

A model folder placed in `~/.goethe/models/<org>__<name>` is registered
with `goethe scan --yes`. That is how the bf16 reranker and the private
quantized model are installed (download with `huggingface_hub` and an
`HF_TOKEN`).

Launch flags that matter, all encoded in `deploy/zakazserver/goethe-phase.sh`:

- Embedding and reranker need `--is-embedding`; both run with
  `--disable-cuda-graph` to save memory.
- XLM-RoBERTa cross-encoders also need `--disable-radix-cache
  --chunked-prefill-size -1 --attention-backend triton`, or SGLang asserts
  on token positions.
- Goethe sizes the KV cache from `--ctx` only (`--mem-fraction-static` is
  managed by Goethe). `--ctx 4096` gave the LLM 1,965 tokens and cut JSON
  answers off; `--ctx 12288 --max-conc 4` gives about 6,100 tokens, room
  for several pages in flight.
- Qwen3 models get a reasoning parser automatically; the extractor sends
  `chat_template_kwargs: {enable_thinking: false}` so answers land in
  `content`.

### Host workarounds (redo after `goethe update`)

- **glibc 2.43 vs CUDA 13.0.** Ubuntu 26.04's math headers declare
  `rsqrt`/`rsqrtf` `noexcept`, CUDA 13.0's `crt/math_functions.h` does not,
  so SGLang's JIT kernels fail to compile. Add `noexcept(true)` to those two
  declarations in `~/.goethe/py-env/.../nvidia/cu13/include/crt/math_functions.h`
  (keep the original next to it).
- **Certificate without a hostname.** Goethe's generated certificate has no
  subjectAltName, so verified HTTPS fails. Replace
  `~/.goethe/nginx/certs/server.{crt,key}` with a self-signed pair for
  `goethe`, `localhost`, `127.0.0.1` and the Docker bridge address; the
  installer keeps an existing certificate. Clients trust it through
  `PAPER_TRAIL_MODEL_CA_BUNDLE`, which applies to model calls only.

### Network

- `goethe gateway --bind <docker bridge address>`: reachable from
  containers, not from the LAN.
- `goethe allowlist --add 127.0.0.1/32` and `--add 172.16.0.0/12` (Docker
  networks); add the host's own address if you tunnel to it over SSH.
- Firewall: allow the Docker networks to the gateway port only.
- One API key for the application: `goethe key --create paper-trail --rpm 0 --raw`.
- Containers reach the host as `goethe` (`extra_hosts: host-gateway`).

## Our quantized model

Built reproducibly on a Hugging Face Job, scripts in `scripts/ml/quantize/`:

1. `build_calibration.py` picks 512 long chunks of the municipality's own
   official sources (private dataset `unnobatroo/paper-trail-calibration-hu`).
2. `awq_job.py` runs llm-compressor 0.14 (pinned, `awq_job.py.lock`) on an
   A10G: W4A16 asymmetric AWQ, 256 samples × 512 tokens (512 × 1024 ran out
   of memory), output in compressed-tensors format. About 15 minutes, under
   one dollar. The result is uploaded to a **private** repository; it is
   made public only after it beats the alternative on the evaluation.

```sh
hf jobs uv run --flavor a10g-large --timeout 2h --secrets HF_TOKEN \
  scripts/ml/quantize/awq_job.py Qwen/Qwen3-4B-Instruct-2507 \
  unnobatroo/paper-trail-calibration-hu unnobatroo/paper-trail-qwen3-4b-instruct-hu-awq
```

## Evaluation

`scripts/ml/eval_extraction.py` runs an extractor over the strategy pages
that hold human-accepted commitments and reports recall (accepted
commitments found), receipt rate (answers whose quote is verbatim on the
page) and seconds per page. Same settings for both models
(`--ctx 12288`, 4 pages in flight, 35 pages, 44 commitments):

| Model | Recall | Receipt rate | s/page |
|---|---|---|---|
| `Qwen/Qwen3-4B-AWQ` (official) | 31.8% | 66.5% | 6.3 |
| ours, first run | 47.7% | 73.6% | 10.0 |
| ours, with field-length limits and the coded-heading prompt | **59.1%** | 69.5% | 6.5 |

Read these honestly: the accepted commitments were originally picked from
the rule-based extractor's suggestions, so the test measures "does the
model find what the rules found" (rules score 100% by construction), and
three of the 44 are not real commitments. Production runs rules and the
LLM together. The difference also mixes the newer base model with the
calibration. Retrieval has its own benchmark,
`scripts/ml/benchmark_retrieval.py`.

## Improving the model

Real improvement needs labels on the LLM's own suggestions. Every confirm
and reject in the workspace is one ([[Reviewing]]). With a few hundred,
the plan is a LoRA fine-tune of the base model on those decisions as a
Hugging Face Job, the same AWQ step, and evaluation on held-out decisions
before switching.
