This page follows one strategy PDF from the moment it's uploaded to the moment it has a reviewed paper trail, and stops at each step to explain why that step exists. If you want to understand the machine before you trust what it says, this is the page for you. Any unfamiliar word should be in [[Concepts]].

## The parts

Before following the PDF, it helps to know what's actually running:

```mermaid
flowchart LR
    R(["Reviewer's browser"]) --> APP
    subgraph APP ["One Python process, port 8000"]
        UI["Review app<br/>React, static files"] -->|"HTTP /api"| API["REST API<br/>FastAPI routers"]
    end
    API --> DB[("PostgreSQL + pgvector<br/>records, cache, job queue")]
    W["Job worker<br/>reads PDFs, searches"] --> DB
    W --> M["Model server<br/>LLM, embeddings, reranker"]
    W --> S["Web search<br/>SearXNG or DuckDuckGo"]
    W --> O["Official websites<br/>allowlisted only"]
```

The review app is a thin React frontend (`frontend/`) that the API serves as static files at `/`. It only shows what the REST API returns and sends the reviewer's decisions back, so every rule, whether it's validation, an "unknown candidate" error or the review-key check, lives in the API and nowhere else. The frontend's types are generated from the API's OpenAPI schema, and CI fails if they drift.

Anything slow becomes a job. Reading a 150-page PDF with an LLM takes minutes, and so does an evidence search, so the API only queues that work and answers right away. In development a thread pool inside the app picks the job up. In production a separate worker process claims it from a queue table in Postgres.

That worker is deliberately powerless when it comes to decisions. It logs into the database with a role that isn't allowed to accept candidates, accept links or create commitments, so even a bug in the worker can't put anything on the record. [[Database]] shows exactly how the permissions are set up.

## The pipeline

With the parts in mind, here's the route a strategy takes:

```mermaid
flowchart TD
    A["Strategy PDF"] --> B["Pages of plain text"]
    B --> C["LLM extraction<br/>JSON answers with a quote"]
    C --> D{"Receipt check<br/>is the quote on the page?"}
    D -- "no" --> X1["dropped"]
    D -- "yes" --> E["Candidates"]
    E --> F{"Human review<br/>a real promise?"}
    F -- "reject" --> X2["Rejected"]
    F -- "confirm" --> G["Commitments"]
    G --> H["Evidence search<br/>official sources of the owner"]
    H --> I["Links<br/>suggested, unreviewed"]
    I --> J{"Human review<br/>does it show it?"}
    J -- "reject" --> X3["Rejected link"]
    J -- "accept" --> K["Trail<br/>evidence, status, money, findings"]
    G -. "nothing accepted" .-> L["Gap"]
```

It alternates: the machine does a stage, a person checks it, the machine does the next stage, a person checks that. The rest of this page goes through those four stages in order.

## Stage 1: reading the strategy

It starts when someone picks a PDF in the workspace's *Ingest* dialog, which queues an ingest job.

First the parser turns each page into text. By default that's pypdf, which is quick and gives plain text. Docling (`PARSER=docling`) is the heavier option: it understands layout and tables and can OCR scanned pages, and if it falls over, pypdf takes over.

The pages then go to the LLM a few at a time (`LLM_WINDOW`, which is 1 page in production). The prompt says, roughly, "return only JSON, and for each commitment give its type, a short title that keeps any printed code exactly, a sentence or two, the page number and a short verbatim quote". It also says what *not* to report: background and situation analysis, vision statements, SWOT lists, opinions from residents or partners (survey results and feedback tables), and funding programmes or laws that belong to other bodies, like the EU or the state, and that the municipality only describes. Several of these calls run at once (`LLM_CONCURRENCY`) so the GPU doesn't sit idle.

Each request also carries a JSON schema with length limits (120 characters for the title, 400 for the text, 300 for the quote), and the model server is forced to answer in that shape. Without it, small models tend to paste in whole paragraphs, run out of tokens and never close the JSON.

Even with the schema, some answers get cut off, so the retries are built not to lose pages. If a multi-page window fails, each page is asked again on its own. If a single page's JSON still gets cut off, which happens on dense pages that blow the token budget, the page is split in half and each half is asked separately, up to two levels deep. A server error on one half only skips that half. Either way, the quotes are still checked against the whole page. A page whose answer stays unusable isn't recorded as read, so the next run tries it again, but only up to three runs in a row: after that ingest gives the page up, logs it and names it in the job's progress ("skipped unreadable pages [2]"). Server errors don't count toward that limit, so an outage can't use a page up, and a page that reads successfully starts its count over.

That check is the receipt check, and it's the heart of this stage. For each answer, Paper Trail looks for the quote on the page the model named. Whitespace is ignored, because PDF text is full of stray spaces inside words ("bizonyít ékalapú") while the model quotes the clean word. If the quote is found, what gets stored is the exact span of the raw page text, not the model's version of it. If it isn't found, the answer is dropped.

The answers that survive go through a few more filters. Anything that isn't an objective, measure, target or indicator goes. A leading code like `M1.2` (or a dotted number in front of a heading, like "1.01 Carbon...") is only kept if the page really prints it, since models like to turn "1.01" into "M1.01", and a quantity like "1.5 million trees" never counts as a code. Strategies also tend to have fact sheets with rows like "Időtáv: 2021-2030" ("Timeframe") or "Felelős: Jegyző" ("Responsible: the notary"). A quote that starts with one of the profile's `form_labels` (matched as whole words), or that's mostly labels and numbers, is a form row rather than a promise, so it's dropped too. Last come duplicates: two answers on the same page quoting the same passage are one commitment. Their numbers have to match, though, so "200 fa" ("200 trees") and "500 fa" stay separate however similar the rest is, and a quote without numbers is never merged into one that has a quantity.

Whatever's left is stored as candidates in the *To confirm* stage.

All of this depends on an LLM. Without one configured (`LLM_BASE_URL` and `LLM_MODEL`), an ingest still records the document but finds nothing, and the job tells you so. There used to be regex rules as a fallback, but they only ever matched one city's layout, so they were removed.

The point of receipts is simple. An LLM can produce a perfectly believable promise that the document never made. Insisting on a verbatim quote, and then finding it on the page ourselves, turns every candidate into something a reader can verify in a few seconds. It also means the reviewer is judging the source, not the model's paraphrase of it.

## Stage 2: a person confirms

Next a reviewer reads each candidate's quote and clicks Confirm or Reject ([[Reviewing]] covers the screen). Confirming creates a commitment, and the candidate's code, page, deadline and target carry over to it. The new commitment also gets a suggested asset owner based on cue words in its text from the language profile (water utility words, district heating words, city words, national words, and the district if nothing matches). The reviewer can change that later.

The review service won't confirm a candidate unless its receipt was verified. If you try, the API answers `422`.

The reason a person has to click here is that "is this a real promise by this municipality?" is a judgement call. Background statistics, EU targets and section headings all look like promises to a model. A wrong commitment only wastes a search, but a wrong *accepted* one would quietly corrupt the record.

## Stage 3: the evidence search

For each confirmed commitment, *Find evidence* queues a search job. Here's one search from start to finish:

```mermaid
sequenceDiagram
    actor Rev as Reviewer
    participant UI as Workspace
    participant Q as Job queue (Postgres)
    participant W as Worker
    participant S as Search (SearXNG)
    participant Web as Official sites
    participant M as Model server
    participant DB as Postgres + pgvector

    Rev->>UI: press s (Find evidence)
    UI->>Q: queue find_evidence job
    W->>Q: claim job (lease)
    W->>DB: which sources? registry rows for this owner
    W->>S: site:domain + short query, per domain
    S-->>W: up to 5 URLs per domain
    W->>Web: fetch each new URL once (allowlist checked)
    Web-->>W: page text
    W->>M: embed new passages (once per model)
    W->>DB: store pages + passage vectors
    W->>DB: hybrid match: vectors + keywords, fused
    DB-->>W: top 20 passages
    W->>M: rerank the 20 with a cross-encoder
    W->>W: best passage per document, read it with audit rules
    W->>DB: store up to 5 evidence rows + unreviewed links
    UI->>Q: poll every 2 seconds
    UI-->>Rev: "Search done: 3 possible matches"
```

Before anything else, the worker asks whether the commitment can be checked at all. TypeSafe's Jev reads the strategy's own words and answers one question with a probability: does it name something the district would do, build, fund or organise? A goal, a theme, a measured indicator or a section title leaves no record of being done, so a clear no (below 0.3) means no search; the commitment is done with nothing to look for. The answer is kept with the commitment, so it's asked once. Without a TypeSafe key, or when Jev can't be reached, every commitment is searched. On 90 labelled Józsefváros items this keeps 48 of 50 checkable commitments and skips 28 of 40 that aren't.

The first thing the worker works out is where to look, and that depends on the asset owner. It searches the registry sources with no owner (the municipality's own sites) plus any sources registered for this commitment's owner. Which domain belongs to which owner is data in the database, not code. The allowlist is every host in the registry plus anything in `ALLOWED_DOMAINS`, and with `SITEMAPS=true` the worker also reads the sitemaps and feeds of those domains to find more documents.

Then it searches each allowed domain with `site:<domain>` plus the first ten words of the title and the code. It keeps the query short on purpose, because a full sentence finds nothing on a `site:` search. On the owner's own domains it adds the owner's name, and it always throws in every document URL from the registry.

Each URL it finds is downloaded once and cached in the `pages` table for good. HTML goes through trafilatura, which keeps only the main text, and PDFs go through the parser. Every redirect is checked against the allowlist again, hosts that resolve to private network addresses are refused, and downloads stop at 25 MB.

The fetched text is cut into passages of about 2,400 characters that overlap by 400. Headings and page markers are hard boundaries, and table rows are never split. Each passage then gets an embedding stored in `chunks`. Embeddings are keyed by model, chunk size and text, so running the search again never re-embeds anything, and switching models never mixes vectors from two models.

Now it can actually match. Two rankings run in Postgres. One is dense, which finds the nearest embeddings using an HNSW index. The other is lexical, a full-text keyword match on stems (Postgres's `hungarian` stemmer for Józsefváros, the language profile's text config elsewhere). They're merged with reciprocal rank fusion, which rewards passages that do well in either list. The same two rankings also run over the sites' **corpus**: the documents read into the index ahead of time (`maintenance corpus build`), so a council decision from two years ago can match without any search engine finding it. The fetched pages' best and the corpus's best are fused by rank again, and the top 20 (`RERANK_K`) move on.

Those 20 go to a reranker, a cross-encoder that reads the query and each passage together and scores how well they fit. It's slower than embeddings but much better at telling "about trees" apart from "about these trees". If the reranker isn't available, the job keeps the retrieval order and adds a warning saying so. Passages the reranker scores below 0.3 relevance are dropped.

With a TypeSafe key, Jev then judges the passages that are left, all of a commitment's in one request. For each it answers four small questions: is it about the same project or place, does it report work done, does it record a decision, contract or procurement, is it only a plan? A table in code (`ml/judge.py`) turns the answers into the suggested relationship, with whether the passage names a sum found by code, not asked. A passage clearly about something else is dropped; one Jev isn't sure about is marked "look closer". The answers show as the match's reasons. Without a key, or when Jev can't be reached, the rules below suggest the relationship and the search says so.

After reranking, the best passage per document wins, and the same document showing up at two URLs (same text, or same title and years) collapses into one. The top 5 are then read closely, and this is important: only the matched passage gets read, never the whole document, because a 100-page report contains every cue word somewhere. From the passage the worker pulls organisations, places and dates (GLiNER, plus huSpaCy when it's on), money figures and their budget state (exact regular expressions, see [[Accountability-Rules]]), any cancellation or amendment wording, maintenance-only wording, procurement ids and parcel numbers, and whatever it says about status ("completed", "under way" and so on). It also checks whether the passage was published before the strategy (`BASELINE_YEAR`), in which case it can only ever be background.

Finally each of those passages becomes an evidence row plus a link, with a score you can inspect:

```math
\text{score} = 0.60\,s_{\text{text}} + 0.15\,s_{\text{orgs}} + 0.15\,s_{\text{places}} + 0.10\,s_{\text{years}}
```

Here $s_{\text{text}}$ is the text similarity. The other three count the organisations, places and years the passage shares with the commitment, divided by two and capped at 1, so two shared places already earns the full 0.15. The total is capped at 1 as well.

The suggested relationship comes from simple thresholds on that score, and it's capped at "related, but indirect" whenever an audit rule raised a warning. Sources a reviewer has already decided on for this commitment are skipped, so a repeat search only brings up new things.

## Stage 4: a person judges, and the trail appears

The suggested links show up in the *To review* stage. The reviewer sees the source, the passage, the reasons and any warnings, and either accepts the link (choosing the relationship) or rejects it. The trail is then worked out from accepted links only.

Status comes from accepted direct-implementation evidence, leaving out anything whose contract was later amended or cancelled, and the furthest stage any source states wins (announced, then planned, in preparation, in progress, completed). Money lists each budget state that was found, never a total, along with whether the spending is proven. Findings flag money that was appropriated but not proven spent, spending that's only reported, appropriations that weren't spent, and contracts that were cancelled or amended. Gaps say what's still missing: no implementation evidence, no completion evidence, no measurable target or no confirmed budget.

## Why you can trust it (and what we left out on purpose)

Most of the trust comes from a handful of design choices that show up all over the pipeline. Every claim traces back to a page and a quote, or a URL and a passage, or it doesn't get in at all. Human review is a hard wall: only the review service writes decisions, and the worker's database role physically can't. Once a person has decided on a row it's final, and database triggers stop a re-run from rewriting evidence or links someone already judged. Entities, money, status and audit cues are read from the matched passage, never the whole document. Scores are plain arithmetic, so a bad weight is easy to see and fix, and there's no hidden learned scorer. Pages are fetched and embedded once, which keeps re-runs cheap (one query embedding) and keeps the record of what was read stable. And jobs are durable: they're leased with heartbeats, so if a worker dies its job gets retried, up to five times with backoff, instead of being lost or run twice.

What we didn't build matters just as much. There's no auto-acceptance, no status guessed from deadlines, no adding up of different kinds of money and no LLM-written summaries of evidence. The plain-English notes are labelled reading aids that never decide anything. The thinking behind all of that is that a wrong rule is visible and fixable, while a wrong generated sentence just sounds confident.

[[Accountability-Rules]] goes deeper into the audit rules from stage 3, [[Models]] covers the models behind stages 1 and 3, and [[Getting-Started]] lets you run the whole loop yourself.
