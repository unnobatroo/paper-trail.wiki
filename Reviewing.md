This page explains how to use the app: reading the overview, sharing a
commitment, confirming promises, and judging evidence. You don't need a
technical background.

## The two views

- **Overview** shows what the public record says about the whole strategy. It's
  the first page you see. From it, you open any commitment's own page.
- **Review** is where people build that record, one commitment at a time.

**Help** opens the guided tour, an introduction, the glossary, and the keyboard
shortcuts. Small "i" icons explain a number or a label where it stands; hover,
tap, or press Enter on them.

## Read the overview

The overview answers one question: is the strategy being delivered? Only
evidence a person confirmed counts. A suggested match is open work, never
progress.

![The overview: the headline figure, the funnel from promises read to evidence, what the sources say, and the list of commitments](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/overview.png)

| Part | What it shows |
|---|---|
| The number at the top | How many tracked commitments have a confirmed source that shows them planned, funded, under way, or done |
| **From promise to proof** | How many promises were read, confirmed, searched, and backed by evidence |
| **What the sources say** | The tracked commitments, split by what their sources show |
| **Deadlines** | Promises whose year is over, and promises due this year or next |
| **What changed since** | Commitments that gained confirmed evidence since a day you pick |
| **Every tracked commitment** | The list. Select a title to open that commitment's page |

Select a line in **What the sources say** or **Deadlines**, or pick a day in
**What changed since**, to narrow the list. The choice is kept in the page's
address, so you can share it. **Show all** clears it.

Indicators aren't tracked, because they name no action to look for. With the
optional judge on, neither are goals and themes; see [[Concepts]].

### What each result means

| Label | Meaning |
|---|---|
| Evidence it's done | A person marked the whole promise as done, based on "direct evidence" |
| Evidence found | A confirmed source shows work on it or money for it |
| City reports progress | Only the city's own progress reports show progress |
| Being checked | The search found possible sources that nobody has judged yet |
| No evidence found yet | The official sources were searched, and nothing confirmed shows progress |
| Not looked up yet | Confirmed, but not searched in full yet |

The public demo still runs an earlier version. There, a promise counts as done
when a confirmed source says the work was completed, and the city's own reports
count like any other source.

### Deadlines

The year comes from the strategy's own words. When a promise names several
years, the last one counts. When no year is found, the commitment has no
deadline.

"Deadline passed" means only that the year is over and nobody marked the promise
as done. It doesn't prove that nothing was done.

### What changed since

The day you pick is compared with the day a person confirmed each source, not
the day the source was published. Sources confirmed before Paper Trail kept
these dates are never counted as new; the card says how many there are.

## Share one commitment

Every confirmed commitment has a page of its own. **Copy link** copies its
address, and the page prints cleanly.

![A commitment's page: the promise in the strategy's words, the confirmed sources, and the strategy's page with the quote marked](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/commitment.png)

It shows the promise word for word, the strategy's page with the quote marked,
the confirmed sources with their quotes, and what's still missing. Matches
nobody has judged are only counted. **Open in Review** takes you to the place
where you can work on it.

## Find your way around Review

![The Review view: the stage tabs, the commitments in page order, and the selected one beside them](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/workspace.png)

Each commitment moves through four stages, shown as tabs with a count:

| Stage | What you do there |
|---|---|
| **To confirm** | Decide whether it's a real promise |
| **To search** | Start the search for evidence |
| **To review** | Judge the matches the search found |
| **Done** | Nothing: every match is decided, or there was nothing to find |

**Rejected** appears once something is rejected. Review opens on the first
stage with something waiting.

- The list follows the order of the strategy. The type menu and the search box
  narrow it.
- Selecting a row opens it beside the list. On a phone, it opens on top.
- Mentions that are only a heading are hidden. **Show N headings** reveals them.
- A promise that appears on several pages has one row. A picker in the detail
  steps through its mentions.

Indicators go from **To confirm** straight to **Done**, because there's no
action to search for.

## Confirm promises

In **To confirm**, answer one question: is this a promise this municipality
made? Read the quote, and check it on the strategy's page below it.

- **Confirm** (`c`) goals, measures, targets, and indicators.
- **Reject** (`r`) everything else: background facts, EU or national
  commitments, headings, and duplicates.
- **Edit** fixes the type or title, or places the commitment under another one.
  Finish with **Save as commitment**. While the form is open, `c` and `r` do
  nothing, so your edits can't be lost.

If the quote wasn't found on its page, you can't confirm the promise.

## Search for evidence

In **To search**, choose **Find evidence** on a row, or **Find evidence for all
N** above the list. **Search again** repeats a search, for example after you
change the asset owner. Sources you already judged don't come back.

## Judge matches

**To review** lists one row per match, grouped by commitment, best first.

![A match: the source's passage, with the choice of how it relates to the promise](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/match-card.png)

1. Compare **The strategy promised** with **The source says**. The source's
   title opens the original page.
2. Under **How does it relate?**, choose one of the five answers, or press `1`
   to `5`. The suggested one is already selected.
3. Choose **Confirm match** (`c`) or **Reject** (`r`). The next match opens.

**Why matched** shows the reasons for the match and any money the passage
names. Some matches carry a warning:

| Warning | Meaning |
|---|---|
| Reports a cancellation | The passage says a contract or project was cancelled |
| Reports an amendment | The passage says it was changed or rescheduled |
| Later amended or cancelled | Another official source changed or cancelled the contract this passage names |
| Maybe routine maintenance | Repairs without an upgrade; it may not be climate action |

A warning doesn't decide for you. Choose the answer that's true: a budget line
for street trees is "budget information," not "direct evidence," because
money alone doesn't prove anyone planted them. A plan or a proposal isn't
"direct evidence" either: something has to be carried out, running, or formally
decided.

## Read the paper trail

Below a confirmed commitment, **Paper trail** groups its confirmed sources, and
**Still missing** lists the gaps. **Asset owner** says which public body owns
the work; changing it changes which sites the next search covers. For the audit
findings, see [[Accountability-Rules]].

## Decide on many rows at once

Select rows with their checkboxes or `x`, then choose an action above the list.
The app asks before it confirms or rejects, because there's no undo. Promises
whose quote wasn't found on its page are left out of a bulk confirm.

<!-- prettier-ignore -->
> [!CAUTION]
> A bulk confirm uses the suggested type, title, and relationship. Use it only
> for rows you've read.

## Keyboard shortcuts

Shortcuts work in **Review** when you aren't typing and no dialog is open.

| Key | Action |
|---|---|
| `j` / `k` | Next or previous row or match |
| `c` / `r` | Confirm or reject what's open |
| `1` to `5` | Choose how the open match relates |
| `s` | Find evidence for the open row (in **To search**) |
| `x` | Select the row for a bulk action |
| `/` | Go to the search box |
| `?` | Show this list |

## Settings

**Settings** are kept in your browser:

- **Review key**: a shared password some deployments use. Without it, you can
  read everything but change nothing.
- **Reading language**: English titles written by the project's language model
  and labeled AI, with the original underneath, or the original only.
- **Colour scheme**: light, dark, or the same as your device.

## Add a strategy

Choose **Ingest** in the header. It appears only if you can make changes.

1. Pick a PDF from the server's document folder.
2. Enter a **Title**, and optionally the **Publisher** and the **Official
   address**. With the address, each quote links to its page in the PDF.
3. Choose **Start reading**.

The header shows the progress. When it finishes, the new promises are in
**To confirm**.

## Next steps

For the meaning of a term, see [[Concepts]]. To erase machine output and start
again without losing decisions, see `reset` in [[Reference]].
