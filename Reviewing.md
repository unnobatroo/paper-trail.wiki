This page explains how to use Paper Trail's app: reading the overview,
confirming promises, and judging evidence. You don't need a technical
background. If you haven't opened the app before, the [[Getting-Started]]
tutorial is a shorter first step.

## The two views

The app has two views, linked at the top of every page. Each has its own
address, so you can bookmark or share either one.

- **Overview** shows what the public record says about the whole strategy. It's
  the first page you see.
- **Review** is where people build that record, one commitment at a time.

The header also has **Ingest** (to read a new strategy, with the review key),
**Help**, and **Settings**. **Help** opens the guided tour, the introduction,
the glossary, and the keyboard shortcuts. While a strategy is being read or
evidence is being searched, the header shows the progress.

## Read the overview

The overview answers one question: is the strategy being delivered? It counts
only evidence a person confirmed. A suggested match is open work, never
progress.

![The overview: the headline figure, the funnel from promises read to confirmed evidence, and the split of what the sources say](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/overview.png)

The overview has four parts:

- **Commitments with a paper trail** is the headline: how many tracked
  commitments have confirmed evidence that they're planned, funded, under way,
  or done.
- **From promise to proof** shows how far the checking has come: promises read
  from the strategy, confirmed as commitments, searched for evidence, and
  backed by confirmed evidence.
- **What the sources say** splits the tracked commitments by what their sources
  show: done with evidence, evidence of progress, searched with no progress
  found, matches to review, or not searched yet. Select a line to list those
  commitments below. Accepted background or indirect evidence alone doesn't
  count as progress.
- The list of tracked commitments shows each one's verdict. **Open** takes you
  to the commitment in **Review**.

Commitments with nothing to look for, such as goals and indicators, aren't
counted in the split; a note under it says how many there are. Before anything
is confirmed, the overview says so and offers **Start reviewing**.

## Find your way around Review

**Review** shows the stages along the top, the commitments in the middle, and
the selected one beside them.

![The Review view: the stage tabs and search at the top, the commitments in page order, and the selected one with its quote and the strategy page it was read from](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/workspace.png)

The parts work like this:

- The stage tabs follow a commitment's path: **To confirm**, **To search**,
  **To review**, and **Done**, each with a count. **Rejected** appears once
  something is rejected.
- The search box matches titles, text, and codes.
- The list shows commitments in the strategy's order. Each row shows its page,
  its title, and the quote under it, so you can judge most rows without opening
  them. Titles leave out plan codes such as "M1.1.1."
- The type menu above the list narrows it to objectives, targets, measures, or
  indicators. It appears only when there's more than one type.
- Selecting a row opens it beside the list. Drag the divider to resize the two.
  On a phone, the detail opens as a sheet.

Mentions that are only a heading, such as "Stratégiai cél: Klímabarát város,"
are hidden, because they don't say what will be done. **Show N headings**
reveals them so you can reject them in bulk; **Hide headings** hides them
again.

When the same title and type appear on several pages, they share one row. A
picker in the detail lets you step through the mentions; **Confirm** and
**Reject** act on the one shown.

## What the colors mean

Each color has one meaning throughout the app and always appears next to a word
that says it.

| Color | Meaning |
|---|---|
| Green | Done, confirmed, "evidence it happened," completed; the **Confirm** buttons |
| Red | Rejected, cancellations, audit findings; the **Reject** buttons |
| Amber | Needs attention: a decision in **To confirm**, a gap, an indirect relationship |
| Blue | Information or work in progress: **To search**, supporting evidence, money, plans |
| Violet | **To review**: a judgment in progress |
| Gray | Metadata, background material, "probably unrelated" |
| Yellow | Only the marker on the strategy's page |

## How a commitment moves

Every row is in one stage, and your decisions move it along.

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
    Search --> Done: search finds nothing, or nothing to look for
    Review --> Done: every match decided
    Done --> Review: a new search finds new matches
    Done --> [*]
    Rejected --> [*]
```

Indicators skip **To search**, because they describe how progress is measured,
not work someone did. With the judge configured, a commitment that names no
action, such as a goal or a theme, also goes to **Done** without a search.

## Keyboard shortcuts

The keyboard is faster than the mouse for long sessions. Shortcuts pause while
you type or while a dialog is open.

| Key | Action |
|---|---|
| `j` / `k` | Move down or up through the rows (in **To review**, the matches) |
| `x` | Select or clear the current row, for bulk actions |
| `c` | Confirm the current row, or the open match with the chosen relationship |
| `r` | Reject the current row or the open match |
| `1` to `5` | Choose how the open match relates (in **To review**) |
| `s` | Start an evidence search for the current row (in **To search**) |
| `/` | Go to the search box |
| `?` | Show this list |

After a decision, the next row opens, so you can work down the list without
the mouse. A second press while a decision is saving is ignored.

## Confirm promises

In **To confirm**, you answer one question: is this a promise this
municipality made?

Selecting a row shows its type, code, and page (a link to the PDF at that
page), its title and quote, the **Confirm**, **Reject**, and **Edit** buttons,
and the strategy's page with the quote marked in yellow.

- Confirm (`c`) goals, measures, targets, and indicators. For example,
  "2027-ig 500 új utcafát ültetünk" ("by 2027 we'll plant 500 new street
  trees") is a target.
- Reject (`r`) everything else: background statistics, EU or national
  commitments the district only mentions, navigation headings, and duplicates.

Confirming says nothing about whether the work happened; the evidence answers
that. To fix the type or title, or to place the commitment under a parent,
choose **Edit**, make the changes, and choose **Save as commitment**.

If the quote can't be found on its page, the app says so and doesn't let you
confirm the candidate.

## Review matches

**To review** works match by match. The list holds one row per suggested
match, under the commitment it was found for, best first.

Selecting a match shows:

- **The strategy promised**: the commitment and its quote.
- **The source says**: the source's title (a link that opens in a new tab), its
  publisher, date, and kind, a status sentence such as "This source says the
  work was completed.," and the passage. **Show all** expands a long passage.
- **How does it relate?**: the five relationships, numbered 1 to 5, with the
  suggested one selected.
- **Why matched**: the reasons, such as "the text is a close match; same place:
  Kálvária tér," and any money mentioned. With the judge configured, the
  reasons include its answers, and an unsure match says "look closer."

**Confirm match** (`c`) applies the relationship you chose; **Reject** (`r`)
turns the match down. Either way, the next match opens.

Some matches carry warnings:

| Warning | Meaning |
|---|---|
| Reports a cancellation | The passage says a contract or project was cancelled. |
| Reports an amendment | The passage says it was amended or rescheduled. |
| Later amended or cancelled | Another official source amended or cancelled the contract this passage names. |
| Maybe routine maintenance | Repair wording without upgrade wording; it may not be climate action. |
| Gray chips | Procurement or EU project IDs the passage names. |

Warnings don't decide for you. You can accept a flagged passage if you choose
the relationship that's true. For example, a budget decree line for street
trees is "budget information," not "evidence it happened": a sum alone doesn't
prove anyone planted the trees.

## Search for evidence

In **To search**, each row has **Find evidence**, and **Find evidence for all
N** above the list searches every row shown. A row says **Searching…** until
its search finishes.

**Search again** reruns the search for a commitment that was searched before,
for example after you change its asset owner or someone adds sources. Matches
you already decided are skipped, so you see only new ones.

## Read the trail

Once a commitment has accepted evidence, its **Paper trail** appears in the
detail. It shows:

- **Sources say**: the status the accepted "evidence it happened" reports.
- **Asset owner**: the district municipality, the city government, the water
  utility, district heating, or the national government. Changing it changes
  which sites the next search covers.
- **Money**: each budget state found, and whether spending is confirmed.
- The evidence by kind: Implementation, Supporting, Budget, and Probably
  unrelated.
- **Audit findings** and **Still missing**, the gaps. See
  [[Accountability-Rules]].

## Act on many rows at once

To handle a batch you've read, select rows with their checkboxes or `x`. The
actions for the selected stages appear above the list:

- **To confirm** rows: **Confirm N** and **Reject** act on every open mention,
  using the suggested type and title. Every receipt is checked first.
- **To search** rows: **Find evidence N** queues a search per commitment.
- **To review** rows: **Confirm matches** and **Reject** act on every pending
  match, each with its suggested relationship.

**Clear** empties the selection.

<!-- prettier-ignore -->
> [!CAUTION]
> Bulk confirm trusts the suggested type and title. Use it only for rows you've
> read.

## Read in English or the original

**Reading language** in **Settings** switches the language of the app's text.

- In English, rows with a note show an English title labeled AI, with the
  original underneath.
- In the original language, the app shows only the source text.

Notes are written ahead of time by the project's LLM; see [[Reference]]. A note
also adds a card with a summary and "AI suggests: accept," "reject," or
"unsure." It's a suggestion only. **Glossary** in **Help** explains the
strategy's codes (`M` is mitigation, `A` is adaptation).

## Use the review key

On a deployment with a review key, every change needs it: confirming,
rejecting, searching, ingesting, and changing the owner.

1. Open **Settings** in the header.
2. Paste the key into **Review key** and choose **Save**.

The browser remembers the key. Without it, the app is read-only: a note above
the decision buttons says so, and the buttons are disabled. Saving an empty key
clears it. The key is one shared password for the team, not a personal
account; ask your operator for it.

## Read a strategy in

To add a strategy, choose **Ingest** in the header.

1. Pick a PDF from the server's document folder.
2. Enter a **Title**, such as "Józsefváros klímastratégia 2021." It's required.
3. Optional: enter the **Publisher**, such as "Józsefvárosi Önkormányzat," and
   the **Official address**. With the address, the app links each quote to its
   page in the PDF.
4. Choose **Start reading**.

The header shows progress. A page that can't be read after a few tries is
skipped and named. When the job finishes, the new candidates appear in
**To confirm**.

## Label well

Every confirm and reject also becomes training and test data for the
extraction model; see [[Models]]. To keep that data useful:

- Answer only the one question: is this a promise the municipality made?
- Reject as carefully as you confirm. The model learns most from its mistakes.
- When you're unsure, skip the row. Unreviewed pages are left out of training.

## Start over (operators)

You can erase machine output and regenerate it without touching any human
decision. These commands need the database owner login in `DATABASE_URL`.

```sh
python -m paper_trail.maintenance reset          # dry run: prints what would go
python -m paper_trail.maintenance reset --yes    # erase generated rows
python -m paper_trail.maintenance rerun          # queue a search for every commitment
```

`reset` removes unreviewed links, evidence no decision points at, unreviewed
candidates that never became commitments, finished jobs, and orphaned notes.
Decided links, commitments, and reviewed candidates stay. `--cache` also drops
fetched pages and passage vectors.

<!-- prettier-ignore -->
> [!WARNING]
> `--everything` empties every table except language profiles and places,
> including decisions and the source registry. Take a backup first.

`rerun` queues jobs that only a worker process runs; see [[Deployment]].

## Next steps

For the endpoints and settings behind these buttons, see [[Reference]].
