The review workspace is the one screen where people confirm promises and judge evidence, and this page walks you through using it. You don't need a technical background. Operators who want to know what their reviewers see will find it useful too. If you've never opened the workspace before, the [[Getting-Started]] tutorial is a gentler first step, since this page assumes you've already got one open.

## Finding your way around the screen

Here's the workspace on the Józsefváros deployment:

![The review workspace: the stage tabs and search at the top, the list of commitments in page order on the left, and on the right the selected one with its quote and the strategy page it was read from, the quote marked](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/workspace.png)

The bar along the top holds the stages, in the order a commitment travels: *To confirm*, *To search*, *To review*, *Done* and *Rejected*, each with how many wait there, and *All* for everything except rejected rows. Beside them are the search box (it matches title, text and code), **Ingest**, the **Glossary**, **Shortcuts** and **Settings** (review key, reading language and colour scheme). On a narrow screen the actions show only their icons, and on a phone the stages are one row you can scroll sideways. While a strategy is being read or evidence is being searched, the bar shows the progress.

Under the bar, the list on the left shows the commitments in the order of the strategy, by page. Each row has its page, its title and, under the title, the quote that makes it a commitment, so most rows can be judged without opening them. Titles are shown without the strategy's plan codes ("M1.1.1", "A1.2.2."), which say where an item sits in the plan, not what it promises.

Mentions that are only a **heading** wait out of sight: the quote is just the title, maybe with a label in front ("Stratégiai cél: Klímabarát város"), and says nothing about what will be done. Anything after the title, a sentence or a number, makes it a commitment. The line above the list says how many headings are hidden, with **Show N headings** to see them (and reject them in bulk) and **Hide headings** to put them away again. Once you've decided on a heading, it's a reviewed row like any other. The tabs above the list narrow it to one kind (objectives, targets, measures or indicators); they only appear when there is more than one kind to choose from. The stage and kind are kept in the URL (`/?stage=review&type=measure`), so you can bookmark a view or send it to someone.

Clicking anywhere on a row opens it in the pane on the right, and the first row opens by itself. You can drag the divider between the two to make either wider. On a phone the pane opens as a sheet over the list.

One row can actually stand for several **source mentions**. When the same title and type turn up on several pages, say a heading and its fact sheet, they're grouped into one row, and a *Source mention* picker in the detail pane lets you step through them. Confirm and reject act on whichever mention is showing.

## What the colours mean

Each colour means one thing everywhere in the app, and always sits next to a word that says it:

| Colour | Means |
|---|---|
| green | done, confirmed, "evidence it happened", completed; the **Confirm** buttons |
| red | rejected, **Reject**, cancellations, audit findings |
| amber | needs your attention: a decision (*To confirm*), a gap, an indirect relationship |
| blue | information or work in progress: *To search*, Searching…, supporting evidence, money, plans |
| violet | *To review*: a judgement in progress |
| grey | metadata, background material, "probably unrelated" |
| yellow | only the marker on the strategy's page |

Each stage tab has its own icon in its colour (an inbox for *To confirm*, a magnifier for *To search*, scales for *To review*, a tick for *Done*, a no-entry sign for *Rejected*), and in *Done* each row says what its sources report ("Says: completed") in that report's colour.

## How a commitment moves

Every row is in one stage, and your clicks move it along:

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

In *To confirm* you decide whether a candidate is a real promise. In *To search* you start an evidence search, and in *To review* you accept or reject what it suggested. *Done* needs nothing from you, though you can still search again or change the asset owner, and *Rejected* is there so decisions stay visible. Indicators skip *To search* entirely, because they describe how progress is measured rather than work someone did, so there's nothing to search for.

## Keyboard shortcuts

Once you get going, the keyboard is a lot faster than the mouse:

| Key | Action |
|---|---|
| `j` / `k` | move down / up through the visible rows (in *To review*, through the matches) |
| `x` | select or unselect the current row (for bulk actions) |
| `c` | confirm the current row (in *To confirm*), or the open match with the chosen relationship (in *To review*) |
| `r` | reject the current row (in *To confirm*), or the open match (in *To review*) |
| `1` to `5` | choose how the open match relates (in *To review*) |
| `s` | start an evidence search for the current row (in *To search*) |
| `/` | jump to the search box |
| `?` | show this list (also under **Shortcuts** in the top bar) |

After you confirm or reject a row, the next one opens, so you can work down the list without the mouse. A second press while a decision is still being saved is ignored, so a mention is never decided twice.

## Confirming promises

When you pick a row in *To confirm*, the pane shows a line with its type, its code and the page (a link to the strategy PDF at that page), the title, the quote, the **Confirm**, **Reject** and **Edit** buttons, and under them the strategy's own page with the quote marked in yellow. The page scrolls to the marked lines by itself. If the strategy's server can't be read, the PDF's own viewer takes its place; if the quote's words can't be found in the page's text, the page says so instead of marking a guess. An optional **In plain English** note (more on that below) sits under the buttons.

![The detail pane for a candidate in To confirm: chips, the source mention picker, the quote and the Confirm and Reject buttons](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/confirm.png)

You only have to answer one question here: is this a promise **this municipality** made? If it's a goal, a measure, a target or an indicator, **Confirm** it with `c`. For example, "2027-ig 500 új utcafát ültetünk" ("by 2027 we'll plant 500 new street trees") is a target. Everything else gets **Reject** (`r`). That covers background facts and statistics ("a kerület lakossága 76 000 fő", "the district has 76,000 residents"), EU or national commitments the district only mentions, headings that just help you navigate the document, and duplicates of something you've already confirmed. Keep in mind that confirming says nothing about whether the work got done. That's what the evidence is for.

If the machine got the details a bit wrong, open **Edit**. There you can fix the *Type*, shorten the *Title* or attach the commitment to a parent (*Part of*), like a measure under its objective, and then click **Save as commitment**.

Sometimes you'll see "We couldn't re-find this quote on the page" in red. That means the receipt didn't check out, and the system won't let you confirm the candidate.

## Reviewing matches

*To review* works match by match. The list holds one row per suggested match, under the commitment it was found for, with the source, the relationship the matcher suggests and how close the match is, best first. Opening a match shows the two together, side by side when the details pane is wide enough and one above the other when it isn't:

![Reviewing a match: the list of matches under their commitments on the left; on the right what the strategy promised beside what the source says, the five relationships to choose from and the Confirm match and Reject buttons](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/match-card.png)

**The strategy promised** shows the commitment and its quote; **The source says** shows the source's title (it links out in a new tab), its publisher, date and kind ("Strategy / report" or "Project / update"), a status sentence like "This source says the work was completed." and the passage itself, cut to a few lines with **Show all** when it's long. **How does it relate?** offers the five relationships ("evidence it happened", "supporting evidence", "budget information", "related, but indirect" and "probably unrelated") as cards numbered 1 to 5, one per line, each with what it means spelled out under it and the suggested one marked and chosen. **Confirm match** (`c`) applies the relationship you chose, **Reject** (`r`) turns the match down, and the next match opens either way. These buttons stay pinned to the bottom of the pane, however long the passage is. **Why matched** shows the reasons (for example "the text is a close match; same place: Kálvária tér") and any money figures mentioned.

A commitment with matches, opened from another stage, offers **Review N matches**, which takes you to its first match here.

Some cards also carry warnings in red or amber, and each one means something specific:

| Warning | Meaning |
|---|---|
| Reports a cancellation | this passage itself says a contract or project was cancelled |
| Reports an amendment | this passage itself says it was amended or rescheduled |
| Later amended or cancelled | *another* official source amended or cancelled the contract this passage names |
| Maybe routine maintenance | repair wording without upgrade wording, so it may not be climate action |
| grey chips | procurement or EU project ids the passage names |

Warnings never decide for you, and you can still accept a flagged passage, as long as you pick the relationship that's actually true. A budget decree line for street trees, for instance, is "budget information" and not "evidence it happened", because a money figure on its own doesn't prove anyone planted the trees.

In *To search*, **Find evidence for all N** above the list starts a search for every commitment shown, and each row has its own **Find evidence**; a row whose search is running says **Searching…** until it finishes. **Search again**, on a commitment that was searched before, runs the search one more time, which is handy after you've changed the asset owner or someone has added sources. Anything you've already decided on for this commitment is skipped, so you'll only see new matches.

## The trail panel

Once a commitment has accepted evidence, the pane shows its **Paper trail**, drawn as a trail: a line down the side with a step for each kind of evidence.

It opens with a summary line (kind, deadline, target and who's responsible) and the status the sources report, like **Source says: completed**, which is only ever taken from accepted "evidence it happened" sources. Then comes the **Asset owner** picker, where you can choose the district municipality, the city government, the water utility, district heating or the national government. Changing it changes which sites the next search covers. **Money on record** lists the budget states that were found and whether spending is confirmed. After that come the steps of the trail: *Implementation*, *Supporting*, *Budget* and *Probably unrelated*, then **Audit findings** (marked in red) and **Still missing**, which are the gaps. [[Accountability-Rules]] explains where the warnings and findings come from.

## Bulk actions

When you've read through a batch of rows, you can handle them together. Tick them with the checkboxes (a click anywhere in the checkbox column counts) or `x`, and the actions that fit the stages you picked appear on the line above the list. For *To confirm* rows it offers **Confirm N** and **Reject**, which act on every open mention in those rows using the suggested type and title. Every receipt is checked before anything gets written. For *To search* rows, **Find evidence N** queues one search job per commitment. For *To review* rows, **Confirm matches** and **Reject** act on every pending match, each with its suggested relationship. **Clear** empties the selection.

Be careful with bulk confirm, since it trusts the machine's suggested type and title. It's meant for rows you've actually read, not for emptying the queue.

## English or the original

The reading-language choice in **Settings** switches what language the workspace's text is shown in. In **English**, rows that have a **note** show a plain-English title marked **AI**, with the original underneath, and rows without a note show the original with "not translated yet". **Hungarian** (or whatever the profile's language is) shows only the source text.

Those notes are written ahead of time by the project's own LLM (`python -m paper_trail.maintenance notes generate`, see [[Reference]]). A note also adds the **In plain English** card with a summary and "AI suggests: accept / reject / unsure". The card says it's only a suggestion and that you decide, and it really is just that.

The **Glossary** button and the "what does M1.2 mean?" hint under a title explain the documents' jargon (`M` is mitigation, `A` is adaptation and so on). Both come from the language profile.

## The review key

On a deployment with a review key, every change (confirm, reject, search, ingest, changing the owner) needs it. Open **Settings** in the top bar, paste the key into *Review key* and save. It's remembered in this browser only, so you only enter it once. Without it the app is read-only: a note above the decision buttons says so, and the confirm, reject, search and ingest buttons are disabled. Saving an empty key clears it again. The key is one shared password for the whole team, not a personal account, so ask your operator for it.

## Reading a strategy in

To add a new strategy, click **Ingest** in the top bar. Pick a PDF from the server's document folder (you'll get a list, or a filename box if the folder is empty) and give it a *Title*, which is required, like "Józsefváros klímastratégia 2021". Fill in the *Publisher*, like "Józsefvárosi Önkormányzat", and an *Official URL* if you have one. The URL is optional, but it's worth adding, because then the detail pane can link straight to the right page of the PDF. **Start reading** queues the job and the top bar shows the progress. If a page can't be read after a few tries it's skipped and named in the progress. A long strategy can take quite a few minutes, and when it's done the new candidates appear in *To confirm*.

## Labelling well

Every confirm and reject also becomes training and test data for the extraction model ([[Models]]). A confirmed candidate teaches it "this is a promise", and a page where everything got rejected teaches it "there's nothing here". So the way you label really matters. Stick to the one question, whether this is a promise the municipality made, and don't let anything else sway you. Rejections are just as valuable as confirmations, because the model learns the most from its mistakes. And when you're not sure, skip the row rather than guessing, because pages nobody reviewed are simply left out of training.

## Starting over (for operators)

Machine output can be wiped and regenerated without touching any human decisions. These commands need the database owner login in `DATABASE_URL`:

```sh
python -m paper_trail.maintenance reset          # dry run: prints what would go
python -m paper_trail.maintenance reset --yes    # erase generated rows
python -m paper_trail.maintenance rerun          # queue an evidence search for every commitment
```

`reset` removes unreviewed links, evidence that no decision points at (along with its money figures and contract links), unreviewed candidates that never became commitments, finished jobs, and notes on items that no longer exist. Decided links, commitments and confirmed or rejected candidates all stay. Adding `--cache` also drops fetched pages and passage vectors. `--everything` empties every table except language profiles and places, which includes the decisions and the source registry, so take a backup before you use it.

`rerun` puts jobs on the database queue, which only a worker process reads, and that's how production runs ([[Deployment]]). For the full list of endpoints and settings behind these buttons, see [[Reference]].
