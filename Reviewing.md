Everything happens in one workspace. Each row is a commitment and shows
where it is: **to confirm**, **to search**, **to review**, **done** or
**rejected**. Filter pills carry live counts; rows group by type
(objectives, measures, targets). The detail panel docks to the right from
1280 px, opens as a slide-over below that and fills the screen on phones.

## Keyboard

| Key | Action |
|---|---|
| `j` / `k` | move down / up |
| `x` | select (bulk actions follow the stage of the selection) |
| `c` | confirm |
| `r` | reject |
| `s` | start an evidence search |
| `enter` | open the panel |
| `/` | focus search |
| `⌘K` | command palette |

On a deployment with a review key, the first change asks for it once per
browser. The key is entered at runtime and never built into the frontend.

## Confirming commitments

A candidate shows its page and exact quote. Confirm (`c`) when it is a
promise **this municipality** made: a goal, a measure, a target or an
indicator. Reject (`r`) background facts, statistics, EU or national
statements, duplicates and headings that are only navigation. Confirming
says nothing about whether the work was done.

On confirmation the commitment gets a suggested **asset owner**. Change it
in the trail panel if the asset belongs to the city or a utility; the next
evidence search follows the owner (see [[Accountability-Rules]]).

## Reviewing matches

Each suggested match shows the source, the passage, the reasons and any
warnings:

- **Later amended or cancelled**: another official source amended or
  cancelled the contract or project this passage names.
- **Reports a cancellation / an amendment**: the passage itself does.
- **Maybe routine maintenance**: repair wording without upgrade wording.
- Grey chips are procurement or project ids the passage names.

Warnings never decide. You can still accept a flagged passage; choose the
relationship that fits (direct implementation, supporting, budget,
related but indirect).

## Labeling well

Every confirm and reject is also training and evaluation data for the
extraction model (see [[Models]]). What helps most:

- Judge one question only: is this a promise the municipality made?
- Rejections are as valuable as confirmations; the model learns most from
  what it got wrong.
- Skip when unsure rather than guess.
- With the keyboard a row takes 5 to 10 seconds; 250 rows is under an hour.

## Starting over

Operators can erase machine output and run the pipeline again without
touching human decisions:

```sh
python -m paper_trail.maintenance reset          # dry run, counts only
python -m paper_trail.maintenance reset --yes    # erase generated rows
python -m paper_trail.maintenance rerun          # queue evidence search for every commitment
```

`reset` removes unreviewed links, unreferenced evidence and budgets,
unreviewed candidates that never became commitments, and finished jobs.
`--cache` also drops fetched pages and chunks, which is required after
changing the embedding model. `--everything` empties all tables including
decisions; take a backup first. See [[Deployment]] for running it in the
production stack.
