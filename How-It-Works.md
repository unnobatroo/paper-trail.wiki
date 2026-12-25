This page follows one strategy PDF from upload to a reviewed paper trail and
explains why each step exists. For unfamiliar terms, see [[Concepts]].

## The parts

Four kinds of process do the work: the app in your browser, the API, a
background worker, and the services the worker calls.

```mermaid
flowchart LR
    R(["Reviewer's browser"]) --> APP
    subgraph APP ["One Python process, port 8000"]
        UI["App<br/>React, static files"] -->|"HTTP /api"| API["REST API<br/>FastAPI routers"]
    end
    API --> DB[("PostgreSQL + pgvector<br/>records, cache, job queue")]
    W["Job worker<br/>reads PDFs, searches"] --> DB
    W --> M["Model server<br/>LLM, embeddings, reranker"]
    W --> J["Judge (optional)<br/>TypeSafe's Jev"]
    W --> S["Web search<br/>SearXNG or DuckDuckGo"]
    W --> O["Official websites<br/>allowlisted only"]
    W --> A["Wayback Machine<br/>copies of confirmed sources"]
```

The roles are split as follows:

- The app (`frontend/`) shows what the API returns and sends decisions back.
  Every rule, including validation and the review-key check, lives in the API.
  The app's types are generated from the API's OpenAPI schema, and CI fails if
  they drift.
- The API queues slow work as jobs and answers right away. Reading a 150-page
  PDF or searching for evidence takes minutes.
- The worker claims jobs from a queue table in Postgres. In development, a
  thread pool inside the API runs them instead.
- The worker's database role can't accept candidates, accept links, or create
  commitments, so a bug in the worker can't add anything to the record.
  [[Database]] shows the permissions.

## The pipeline

Machine steps and human checks alternate. The machine does a stage, a person
checks it, and the next stage starts.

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
    G --> H["Evidence search<br/>official sources and corpus"]
    H --> I["Links<br/>suggested, unreviewed"]
    I --> J{"Human review<br/>does it show it?"}
    J -- "reject" --> X3["Rejected link"]
    J -- "accept" --> K["Trail<br/>evidence, status, money, findings"]
    G -. "nothing accepted" .-> L["Gap"]
```

## Stage 1: reading the strategy

Clicking **Ingest** in the app queues a job that turns the PDF into candidates.

1. The parser turns each page into text. The default, pypdf, is fast. Docling
   (`PARSER=docling`) understands layout and tables and can read scanned pages;
   if it fails, pypdf takes over. Pages with no readable text are named in the
   job's warnings, because any commitments on scanned pages would be missing.
2. The LLM reads a few pages at a time (`LLM_WINDOW`; 1 suits small models), and
   several calls can run at once (`LLM_CONCURRENCY`). The prompt asks for JSON: for
   each commitment, its type, a short title that keeps any printed code, a
   sentence or two, the page, and a short verbatim quote. It also lists what
   not to report: background analysis, vision statements, survey results, and
   programs that belong to the EU or the state.
3. A JSON schema with length limits (title 120 characters, text 400, quote 300)
   forces the answer's shape. Without it, small models paste whole paragraphs
   and run out of tokens.
4. When an answer is cut off, Paper Trail retries in smaller pieces: a
   multi-page window page by page, then a dense page in halves, up to two
   levels deep. A page that stays unreadable for three runs in a row is skipped
   and named in the job's progress. Server errors don't count toward that
   limit.

The receipt check is the core of this stage. For each answer, Paper Trail
looks for the quote on the page the model named, ignoring whitespace (PDF text
often splits words with stray spaces). If the quote is there, Paper Trail
stores the exact text from the page, not the model's version. If it isn't, the
answer is dropped.

A few filters follow:

- Only objectives, measures, targets, and indicators are kept.
- A code such as `M1.2` stays only if the page prints it. A quantity such as
  "1.5 million trees" never counts as a code.
- Fact-sheet rows such as "Időtáv: 2021-2030" ("Timeframe") are dropped. The
  language profile lists these labels (`form_labels`).
- Two answers on one page that quote the same passage merge into one, unless
  their numbers differ ("200 fa" and "500 fa" stay separate).
- An item without a title or text, or whose quote isn't on its page, is left
  out, and a warning names the page and how many were left out. A word split by
  a hyphen at the end of a line still counts as found.

The rest become candidates in **To confirm**. Without an LLM (`LLM_BASE_URL`
and `LLM_MODEL` unset), the job records the document but finds nothing, and
says so.

Receipts exist because an LLM can produce a believable promise that the
document never made. A verbatim quote, found on the page by code, lets you
verify any candidate in seconds, and it means you judge the source rather than
the model's paraphrase.

## Stage 2: a person confirms

A reviewer reads each candidate's quote and confirms or rejects it; see
[[Reviewing]]. Confirming creates a commitment, which keeps the candidate's
code, page, deadline, and target. It also gets a suggested asset owner, based
on cue words in the language profile; the reviewer can change it.

The API refuses to confirm a candidate whose receipt wasn't verified and
returns `422`.

A person decides here because "Is this a real promise by this municipality?"
is a judgment call. Background statistics, EU targets, and section headings
all look like promises to a model.

## Stage 3: the evidence search

**Find evidence** queues a search job for a commitment.

```mermaid
sequenceDiagram
    actor Rev as Reviewer
    participant UI as App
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
    W->>DB: hybrid match over fetched pages and the corpus
    DB-->>W: top 20 passages
    W->>M: rerank the 20 with a cross-encoder
    W->>W: best passage per document, read it with audit rules
    W->>DB: store up to 5 evidence rows + unreviewed links
    UI->>Q: poll every 2 seconds
    UI-->>Rev: "Search done: 3 possible matches"
```

The search runs these steps:

1. Check that it's checkable. With a TypeSafe key, the judge answers whether
   the commitment names something the district would do. A clear no (below
   0.3) means no search. The answer is stored, so it's asked once. On 90
   labeled Józsefváros items, this keeps 48 of 50 checkable commitments and
   skips 28 of 40 that aren't.
2. Decide where to look: the registry's sources with no owner (the
   municipality's own sites) plus the sources for this commitment's owner.
   With `SITEMAPS=true`, the worker also reads those sites' sitemaps and feeds.
   If a site's `robots.txt` can't be read, its sitemaps are skipped and a
   warning names the site. Single pages there can still be opened when the web
   search or the registry names them.
3. Search each allowed domain with `site:<domain>` plus the first ten words of
   the title and the code. Short queries work better on `site:` searches.
   Registry documents are always included.
4. Fetch each URL once and cache it in `pages`. HTML goes through trafilatura,
   which keeps the main text; PDFs go through the parser. Redirects are checked
   against the allowlist, private addresses are refused, and downloads stop at
   25 MB. When some of the pages found can't be read, the search says how many.
   When none can be read, the commitment stays in **To search**, because that
   isn't the same as finding nothing.
5. Cut the text into passages of about 2,400 characters that overlap by 400,
   never splitting a table row. Each passage gets an embedding, keyed by model,
   chunk size, and text, so a rerun never embeds anything twice.
6. Match in Postgres with two rankings: nearest embeddings (an HNSW index) and
   a keyword match on stems (Postgres's `hungarian` stemmer, from the language
   profile). Reciprocal rank fusion merges them. The same search also runs over
   the sites' corpus. The two result lists are fused by rank, and the top 20
   (`RERANK_K`) continue. The corpus is built by separate jobs that follow each
   site's `robots.txt`. If that file can't be read, nothing on the site is
   listed or read, and the worker tries again later. A site that has none allows
   everything.
7. Rerank with a cross-encoder, if one is set up. It reads the query with each passage and
   scores the fit. It tells "about trees" from "about these trees." Passages
   below 0.3 relevance are dropped. Without a reranker, the job keeps the
   retrieval order and warns. Passages that say next to nothing, such as a menu
   or a table of contents, are left out before this step.
8. Judge, with a TypeSafe key. The judge answers four questions about each
   remaining passage in one request: same project or place, work done, a
   decision or contract, only a plan. A table in code (`ml/labelling.py`) turns
   the answers into a relationship. A passage clearly about something else is
   dropped; an unsure one is marked "look closer." One that is clearly only a
   plan is never suggested as "direct evidence." With a judge, the search also
   reads the city's own progress reports in full; see
   [The city's own progress reports](#the-citys-own-progress-reports).
9. Read the passage. The best passage per document wins, and duplicates
   collapse. Only the matched passage is read, never the whole document,
   because a 100-page report contains every cue word somewhere. The worker
   extracts organizations, places, dates, money and its budget state,
   cancellation or amendment wording, procurement IDs, and status wording. A
   passage published before the strategy (`BASELINE_YEAR`) can only be
   background.

Each passage becomes an evidence row and a link with a score you can inspect:

```math
\text{score} = 0.60\,s_{\text{text}} + 0.15\,s_{\text{orgs}} + 0.15\,s_{\text{places}} + 0.10\,s_{\text{years}}
```

$s_{\text{text}}$ is the text similarity. The other three count the shared
organizations, places, and years, divided by two and capped at 1. Without the
judge, thresholds on this score suggest the relationship, capped at "related,
but indirect" when an audit rule raised a warning. Sources a reviewer already
decided on are skipped, so a repeat search shows only new matches.

### The city's own progress reports

A progress report covers hundreds of commitments, so the passage about one of
them is easily outranked. When a registry source is marked with
`--progress-report` and a judge is set up, the search asks the judge about every
passage of that report and suggests the best clear match from each one. It
replaces the ordinary search's passage from the same report.

- One search checks at most 1,000 passages, the closest first, and says so when
  a report has more. That's at most 200 requests, or about 4 cents with Jev.
- If the judge fails partway, the ordinary search's passages are kept, a warning
  says that the reports weren't checked in full, and a commitment that was never
  searched stays in **To search**.
- A report that couldn't be read is named in a warning.
- A report that is also a strategy is left out: a strategy isn't evidence of
  itself.
- Without a judge, a marked report is searched like any other page.

A progress report is the city's word about itself. It shows what the city says
it did, not that someone else checked it. So when such reports are the only
confirmed sources that show progress, the promise's result is "City reports
progress" (`reported`), not "Evidence found." One confirmed independent source
of progress changes that.

The public demo doesn't have this yet.

## Stage 4: a person judges

The suggested links appear in **To review**. The reviewer reads the source, the
passage, the reasons, and any warnings, then accepts the link with a
relationship or rejects it. Paper Trail stores the date of the decision, which **What changed since** uses.
The trail uses accepted links only:

- The deadline is the last year the confirmed quote names, found with the
  profile's `deadline_re` pattern. It never changes the status.
- Status comes from accepted "direct evidence," leaving out contracts
  later amended or cancelled. The furthest stage any source states wins.
- Money lists each budget state found, never a total, and whether spending is
  proven.
- Findings flag money appropriated but not proven spent, spending that's only
  reported, and cancelled or amended contracts.
- Gaps list what's missing: "direct evidence," a person's mark that the promise
  is done, or a confirmed budget.

### When a promise is done

A source that says "completed" can speak of one street out of ten. So a word in
a text never makes a promise done: a reviewer marks the whole promise.

- The mark needs a source confirmed as "direct evidence." The city's own
  progress report is enough, because the reviewer takes responsibility for the
  mark, but the source keeps its label as the city's own.
- It belongs to the whole promise, even when the strategy repeats it and several
  commitments came from it.
- It goes when the last "direct evidence" of the promise is withdrawn or given
  another relationship, and doesn't come back by itself. A reviewer can also
  take it back, with a reason.
- When a contract behind the evidence is later amended or cancelled, the mark
  stays, with a warning beside it; see [[Accountability-Rules]].

Marking is only in the API for now; see [[Reference]].

### Saved copies

A city can change or delete a page, and then the link proves nothing. So
accepting a source also queues a job that keeps a copy of its page on the
Wayback Machine, archive.org's public archive.

1. The worker looks for a copy that already exists, newest first.
2. A copy counts as proof only if it isn't an error page and contains the
   confirmed passage word for word, ignoring whitespace.
3. If none does, the worker asks archive.org for a new copy and checks that
   one too. A new copy without the passage is stored, but marked as no proof.

Sources confirmed as "probably unrelated" are skipped. A failure never changes
the decision: when archive.org is busy, the job is tried again, and
`maintenance save-copies` queues whatever is still missing. The API returns the
copy with each match; the app doesn't show it yet.

<!-- prettier-ignore -->
> [!IMPORTANT]
> These copies are public and hard to remove. Think of that before you confirm
> a page with personal data, or set `SAVE_COPIES=false`.

### What readers can follow

Confirming a source publishes it, so changing that decision later shouldn't
pass in silence. Paper Trail records each time a source is confirmed,
withdrawn, or given another relationship, and each time a promise is marked as
done or loses that mark. Everything but a new source or a new mark is a
correction, and the reviewer can add a reason that readers see. The record never
says who decided.

Readers get this history for the whole site, for one promise, and as an Atom
feed for a feed reader. The feed groups a promise's changes by day, so a long
review session doesn't flood anyone. When a contract behind a done promise is
changed later, its entry says so and gets a new date of update. A source confirmed as "probably unrelated"
is never published as evidence, so it isn't in the history either.

### What a shared link shows

A promise's address, `/promises/{id}`, comes with a title and a picture that
chat apps and social networks show with the link.

- When a promise is marked as done, or confirmed sources show progress, the
  picture shows the result, "Evidence it's done," "Evidence found," or "City
  reports progress," and how many sources there are. Sources confirmed as
  "probably unrelated" aren't counted.
- Otherwise, and when a contract behind the evidence was later changed, it shows only the page and the strategy the promise comes from. A
  missing result can be a gap in our own search, and a shared picture outlives
  its correction.
- A promise nobody confirmed gets no preview.

<!-- prettier-ignore -->
> [!NOTE]
> The public demo still runs an earlier version, without the history, the feed,
> the done mark, and "City reports progress."

## Design choices

These choices make the record checkable:

- Every claim traces to a page and a quote, or a URL and a passage.
- Only the review service writes decisions; the worker's database role can't.
- Database triggers stop a rerun from rewriting evidence or links a person
  already decided.
- Scores are plain arithmetic, so a bad weight is visible and fixable.
- Pages are fetched and embedded once, so reruns are cheap and the record of
  what was read stays stable.
- Jobs are leased with heartbeats. If a worker dies, its job is retried, up to
  five times with backoff.

Paper Trail deliberately leaves out auto-acceptance, status inferred from
deadlines, totals across budget states, and model-written summaries of
evidence. A wrong rule is visible and fixable; a wrong generated sentence just
sounds confident. Notes are labeled reading aids that never decide anything.

## Next steps

Read [[Accountability-Rules]] for the audit rules in stage 3, [[Models]] for
the models behind stages 1 and 3, or follow [[Getting-Started]] to run the
whole loop.
