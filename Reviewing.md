This is the how-to guide for the review workspace, the one screen where people confirm promises and judge evidence. It's for reviewers (no technical background needed) and for operators who want to know what reviewers see. If you've never used it, do the [[Getting-Started]] tutorial first; this page assumes you have a workspace open.

**What you'll learn:** how the screen is laid out, how a commitment moves through the stages, every keyboard shortcut, bulk actions, the English/original toggle, the review key, reading a strategy in, and how to label well.

## The screen

```text
┌ top bar ─────────────────────────────────────────────────────────────────────┐
│ Paper Trail  [deployment]     English | Hungarian  Glossary  Review key  Ingest │
├──────────────────────────────────────────────────────────────────────────────┤
│ [Search commitments]  [All types ▾]   j k move · x select · c confirm · ...   │
│ (All 120) (To confirm 40) (To search 30) (To review 12) (Done 38) (Rejected 9) │
├───────────────────────────────────────────────┬──────────────────────────────┤
│ ▾ Objectives (8)                              │  detail pane                 │
│   Commitment | Stage | Evidence | Page | Goal │  the selected commitment:    │
│ ▾ Measures (64)                               │  quote, matches, trail       │
│   ▶ Fák ültetése a kerületben | To confirm ...│                              │
└───────────────────────────────────────────────┴──────────────────────────────┘
```

- **Top bar.** The deployment's name (if set), the language toggle, the **Glossary** of terms used in the documents, **Review key** (only on deployments that need one), **Ingest** (or a spinner while a strategy is being read), and a dark-mode switch.
- **Toolbar.** A search box (matches title, text and code), a type filter (objectives, targets, measures, indicators) and a reminder of the shortcuts.
- **Stage buttons** with live counts. *All* shows everything except rejected rows; click a stage to see only that stage. The current filter is kept in the URL (`/?stage=review&type=measure`), so you can bookmark or share a view.
- **The table**, one collapsible section per kind. Columns: *Commitment*, *Stage*, *Evidence* (✓ count of accepted sources, "N to review"), *Page* in the strategy, *Goal* (target value and deadline, e.g. "500 fa by 2027"). `▶` marks the row the keyboard is on.
- **The detail pane** on the right shows the selected row. Drag the divider to resize.

> [!NOTE]
> One row can stand for several **source mentions**: when the same title and type appear on several pages (a heading and its fact sheet, say), they're grouped. A *Source mention* picker in the detail pane lets you look at each one. Confirm and reject act on the mention shown.

## How a commitment moves

```mermaid
stateDiagram-v2
    state "To confirm" as Confirm
    state "To search" as Search
    state "To review" as Review
    [*] --> Confirm: extracted with a receipt
    Confirm --> Rejected: reject (r)
    Confirm --> Search: confirm (c)
    Confirm --> Done: confirm an indicator
    Search --> Review: search finds matches
    Search --> Search: search finds nothing
    Review --> Done: matches decided, one or more accepted
    Review --> Search: every match rejected
    Done --> Review: search again finds new matches
    Done --> [*]
    Rejected --> [*]
```

| Stage | What you do there |
|---|---|
| **To confirm** | decide whether a candidate is a real promise |
| **To search** | start an evidence search |
| **To review** | accept or reject the suggested matches |
| **Done** | nothing required; you can still search again or change the asset owner |
| **Rejected** | nothing; shown so decisions stay visible |

Indicators skip *To search*: they describe measurement, not work, so there's nothing to search for.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `j` / `k` | move down / up through the visible rows |
| `x` | select or unselect the current row (for bulk actions) |
| `c` | confirm the current row (in *To confirm*) |
| `r` | reject the current row (in *To confirm*) |
| `s` | start an evidence search for the current row (in *To search*) |
| `/` | jump to the search box |

Clicking a row also selects it for the detail pane.

## Confirming promises

In *To confirm*, the detail pane shows a status chip, an optional **In plain English** card (see below) and the quote under **The strategy says**, plus a link to the strategy PDF at that page when the document has a URL.

**Confirm** (`c`) when the quote is a promise **this municipality** made: a goal, a measure, a target or an indicator. *Example:* "2027-ig 500 új utcafát ültetünk" ("by 2027 we plant 500 new street trees") is a target.

**Reject** (`r`) everything else:

- background facts and statistics ("a kerület lakossága 76 000 fő", "the district has 76,000 residents");
- EU or national commitments the district merely mentions;
- headings that only navigate the document;
- duplicates of a commitment you already confirmed.

Confirming says nothing about whether the work was done. That's the evidence's job.

**Edit before confirming** lets you fix the *Type*, shorten the *Title*, and attach the commitment to a parent (*Part of*), e.g. a measure under its objective. Click **Save as commitment**.

A grey **Unclear** chip with "We couldn't re-find this quote on the page" means the receipt didn't verify. Such a candidate can't be confirmed; the system refuses.

## Reviewing matches

In *To review*, each suggested match is a card, best score first:

- **Chips:** the score (0 to 1), the suggested relationship ("evidence it happened", "supporting evidence", "budget information", "related, but indirect", "probably unrelated") and the kind of source ("Strategy / report" or "Project / update").
- **The source:** title (a link, opens in a new tab), publisher and publication date.
- **Warnings**, in red or amber:

  | Warning | Meaning |
  |---|---|
  | Reports a cancellation | this passage itself says a contract or project was cancelled |
  | Reports an amendment | this passage itself says it was amended or rescheduled |
  | Later amended or cancelled | *another* official source amended or cancelled the contract this passage names |
  | Maybe routine maintenance | repair wording, no upgrade wording; may not be climate action |
  | grey chips | procurement or EU project ids the passage names |

- **A status sentence** such as "This source says the work was completed.", and the quoted passage.
- **Details** (expand it): *Why Paper Trail matched it* ("the text is a close match; same place: Kálvária tér"), money figures mentioned, and a **Relationship** picker with an explanation of each choice. The relationship you pick is applied when you click Confirm.

Warnings never decide. You may still accept a flagged passage; pick the relationship that's true. *Example:* a budget decree line for street trees is "budget information", not "evidence it happened": a money figure alone doesn't prove the trees were planted.

**Search again** re-runs the search, for instance after you changed the asset owner or added sources. Sources you've already decided on for this commitment are skipped.

## The trail panel

Once a commitment has accepted evidence, the detail pane shows its **Paper trail**:

- a summary line (kind, deadline, target, who is responsible);
- **Source says: completed** (or another status), taken only from accepted "evidence it happened" sources;
- the **Asset owner** picker: district municipality, city government, water utility, district heating, national government. Changing it changes which sites the next search covers;
- **Money on record**: the budget states found and whether spending is confirmed;
- the evidence grouped as *Implementation*, *Supporting*, *Budget*, *Probably unrelated*;
- **Audit findings** (red) and **Still missing** (amber), the gaps.

See [[Accountability-Rules]] for what produces the warnings and findings.

## Bulk actions

Tick rows with the table checkboxes or `x`. A bar appears with actions that fit the stages you selected:

| Selection includes | Buttons | What happens |
|---|---|---|
| *To confirm* rows | **Confirm N**, **Reject** | every open mention in those rows, with the suggested type and title. All receipts are checked before anything is written |
| *To search* rows | **Find evidence N** | one search job per commitment |
| *To review* rows | **Confirm matches**, **Reject** | every pending match, each with its suggested relationship |

**Clear** empties the selection.

> [!WARNING]
> Bulk confirm uses the machine's suggested type and title. Use it for rows you've read, not to empty the queue.

## English or original

The toggle in the top bar switches the language of the workspace's text:

- **English** shows plain-English titles where a **note** exists, marked with an **AI** chip, with the original underneath ("ORIGINAL ..."). Without a note you see the original and "not translated yet".
- **Hungarian** (or whatever the profile's language is) shows the source text only.

Notes are written ahead of time by the project's own LLM (`python -m paper_trail.maintenance notes generate`, see [[Reference]]). A note also adds an **In plain English** card with a summary and "AI suggests: accept / reject / unsure". It says "a suggestion only, you decide", and it means it.

The **Glossary** button and the "what does M1.2 mean?" hint under a title explain document jargon (`M` = mitigation, `A` = adaptation, ...). Both come from the language profile.

## The review key

On a deployment with a review key, any change (confirm, reject, search, ingest, changing the owner) needs it. Click **Review key** in the top bar, paste the key, click **Save**. It's stored for this browser only, so you enter it once. Without it, changes fail with "this deployment requires a review key for changes". Saving an empty key clears it.

The key is a shared password for the whole team, not a personal account. Ask the operator for it.

## Reading a strategy in (Ingest)

Click **Ingest** in the top bar:

| Field | What to enter |
|---|---|
| Document | a PDF from the server's document folder (a list, or a filename box if the folder is empty) |
| Title | required, e.g. "Józsefváros klímastratégia 2021" |
| Publisher | e.g. "Józsefvárosi Önkormányzat" |
| Official URL | optional but recommended: the PDF's public address. The detail pane then links straight to the right page |

**Start reading** queues the job; the top bar shows progress. A long strategy can take many minutes. Afterwards the new candidates appear in *To confirm*.

## Labeling well

Every confirm and reject is also training and test data for the extraction model ([[Models]]): a confirmed candidate teaches "this is a promise", and a page where everything was rejected teaches "nothing here". So:

- judge one question only: *is this a promise the municipality made?*
- rejections are as valuable as confirmations; the model learns most from its mistakes;
- skip a row you're unsure about rather than guess. Unreviewed pages are left out of training.

## Starting over (operators)

Machine output can be erased and regenerated without touching human decisions. These commands need the database owner login in `DATABASE_URL`:

```sh
python -m paper_trail.maintenance reset          # dry run: prints what would go
python -m paper_trail.maintenance reset --yes    # erase generated rows
python -m paper_trail.maintenance rerun          # queue an evidence search for every commitment
```

`reset` removes unreviewed links, evidence nothing decided points at (and its money figures and contract links), unreviewed candidates that never became commitments, finished jobs, and notes on items that are gone. Decided links, commitments and confirmed or rejected candidates stay. `--cache` also drops fetched pages and passage vectors. `--everything` empties every table except language profiles and places, decisions and the source registry included, so take a backup first.

`rerun` puts jobs on the database queue, which only a worker process reads. That's how production runs ([[Deployment]]).

## Next

- What the warnings and findings mean: [[Accountability-Rules]].
- Every endpoint and setting behind these buttons: [[Reference]].
