What Paper Trail does, end to end. No prior knowledge needed.

## The shape of it

```mermaid
flowchart LR
    U["Reviewer"] --> C["Caddy<br/>TLS, rate limits"]
    C --> W["Next.js frontend"]
    C --> A["FastAPI API<br/>reads, review decisions, enqueue"]
    A --> P[("PostgreSQL 16<br/>pgvector, job queue")]
    K["Worker<br/>ingest + evidence jobs"] --> P
    K --> G["Goethe model server<br/>embeddings, reranker, LLM (GPU)"]
    K --> S["SearXNG<br/>private search"]
    K --> O["Official sources<br/>registry domains only"]
```

- The browser only talks to the API, through the same origin.
- The API serves reads and human decisions and **enqueues** long work; it
  never runs pipelines itself.
- The worker claims jobs from a durable queue, calls the models, searches
  and fetches only allowlisted official sources.
- Database roles enforce the review wall: the worker's login physically
  cannot accept a candidate, accept a link, create a commitment or change
  a reviewed row (see [[Database]]).

Offline and in tests the same code runs on SQLite, file caches and stub
providers.

## Step one: reading the strategy

An ingest job reads the strategy PDF (Docling, with pypdf as fallback;
raw page text is kept separately from any rendered Markdown). Two
extractors run together:

- **Rules** parse the document's own structure (strategic goals, thematic
  goals, coded measures like `M1.2`, targets) deterministically.
- **An LLM** (our Hungarian-calibrated 4-bit model, see [[Models]]) adds
  commitments written as prose and handles documents without codes. LLM
  items that repeat a rule-based one on the same page are dropped.

Every candidate must carry its **receipt**: the page and a verbatim
excerpt, re-verified against the raw page text. No verified substring, no
candidate. The LLM answers in a JSON schema with length limits, so it
quotes rather than copies paragraphs.

Candidates are a queue, not commitments. A person confirms or rejects each
one in the **to confirm** stage (see [[Reviewing]]).

## Step two: hunting for evidence

For each confirmed commitment, "Find evidence" queues a job:

1. **Route.** The commitment has an asset owner (district, city, water or
   heating utility, state), suggested from its wording and changeable by
   the reviewer. The sources searched are the municipality's own registry
   entries plus the owner's (see [[Accountability-Rules]]).
2. **Search.** One `site:` query per allowed domain through private
   SearXNG, plus every registry document, plus optional sitemap/feed
   discovery.
3. **Fetch.** Each URL once (HTML via trafilatura, PDFs via Docling or
   pypdf), redirects and DNS checked against the allowlist, cached forever.
4. **Chunk.** Structure-aware 2,400-character passages with 400 characters
   of overlap that respect headings and table rows. A table row longer
   than the cap is kept in the source and flagged, never cut.
5. **Embed and retrieve.** Passages are embedded once per model. Dense
   pgvector HNSW similarity and Hungarian lemma lexical matching are fused
   with reciprocal rank fusion; the top 20 are reordered by a
   cross-encoder.
6. **Dedupe.** One passage per document; the same document at two URLs
   collapses.
7. **Read the passage.** Organisations, places, dates, money, status,
   event polarity, contract ids, parcel numbers and maintenance wording
   are judged **on the matched passage only**, never the whole report.
8. **Propose.** A link with a transparent score and plain-language
   reasons, stored as `unreviewed`.

The score is inspectable arithmetic: mostly text similarity plus small
bonuses for shared organisations, places and years. The suggested
relationship (`direct_implementation`, `supporting`, `budget`,
`related_but_indirect`, `probably_unrelated`) comes from thresholds and is
capped when the audit rules raise a warning. It is a hint, never a verdict.

## Step three: review and the trail

Suggested matches arrive in the **to review** stage, each with source,
passage, warnings and suggested relationship. Accepted commitments plus
accepted links form the trail. Commitments without accepted evidence stay
visible as explicit gaps, and the trail lists **audit findings**: money
appropriated but not proven spent, contracts later cancelled.

## What keeps it trustworthy

- **Human review is a hard wall**, enforced in code (only `ReviewService`
  writes decisions) and in the database (worker role grants and triggers).
- **Receipts or nothing.** Every candidate and every evidence passage can be
  traced to a page, an excerpt and a URL.
- **Caching is the cost model.** Pages are fetched once and embedded once per
  model, so a re-run costs one query embedding.
- **Durable jobs.** `SELECT … FOR UPDATE SKIP LOCKED`, leases with
  heartbeats, attempt fencing and backoff. Duplicate submits collapse; a
  dead worker's job is recovered rather than lost or run twice.
- **Ports and adapters.** Storage is a set of protocols
  (`repositories/ports.py`) implemented by SQLite and PostgreSQL; embedder,
  reranker, extractor, parser and search sit behind abstract base classes;
  the audit rules are small injected classes. Services never see a concrete
  backend.

## What we deliberately didn't build

No auto-acceptance, no status inferred from deadlines, no summing of
different money kinds, no LLM-written summaries of sources. Deterministic
rules are boring on purpose: a wrong rule is visible and fixable, a wrong
generated sentence is a confident lie.
