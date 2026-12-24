This page defines the terms the rest of the wiki uses. The terms build on each
other, so read it top to bottom once, then come back when a word is unclear.

The examples follow one promise from a Hungarian district's climate strategy:

> *"Fák ültetése a kerületben: 2027-ig 500 új utcafát ültetünk."*
> ("Planting trees in the district: by 2027 we'll plant 500 new street trees.")

```mermaid
flowchart LR
    D["Strategy document"] -->|"split into"| P["Pages"]
    P -->|"LLM proposes"| C["Candidate<br/>+ receipt"]
    C -->|"person confirms"| M["Commitment"]
    M -->|"search official sources"| E["Evidence<br/>a passage on a web page"]
    M --- L(("Link"))
    E --- L
    L -->|"person accepts"| T["Trail"]
    M -.->|"nothing accepted"| G["Gap"]
```

## From a PDF to a promise

A promise starts as text in a PDF and becomes a commitment only after a person
confirms it.

| Term | Meaning |
|---|---|
| Strategy document | The PDF a municipality publishes about its climate plans, such as Józsefváros's 2021 climate strategy. Paper Trail stores its title, publisher, and official URL. |
| Page | One page of the strategy as plain text. Every promise stays tied to its page, so you can open the PDF there and read the sentence yourself. |
| LLM | A large language model, a program that reads text and answers questions about it. Paper Trail uses a small open one (about 4 billion parameters); see [[Models]]. |
| Candidate | A promise the LLM proposes, waiting for a person to check it. For example: "Fák ültetése a kerületben", a measure from page 31. |
| Receipt | The exact quote a candidate comes from. The LLM must quote the page word for word, and Paper Trail then finds that quote on the page itself. A candidate whose quote isn't on the page is dropped before anyone sees it. |
| Commitment | A candidate a person confirmed as a promise the municipality made. Only a person can create one. A commitment can sit under another, such as a measure under its objective. |
| Code | The label a strategy prints in front of a heading, such as `M1.2`. Paper Trail keeps a code only if the page prints it. |

Strategies use four kinds of commitment, and Paper Trail uses the same four:

| Kind | Meaning | Example |
|---|---|---|
| Objective | A goal, often with a code | "M1 Greener streets" |
| Measure | A concrete action | "M1.2 Planting trees in the district" |
| Target | A number to reach by a date | "500 new street trees by 2027" |
| Indicator | How progress is measured | "Trees planted per year" |

## Checkable commitments

Not every commitment leaves a record of being done. A goal ("climate-friendly
city"), a theme, or a measured indicator has no single action to look for.

Before a commitment's first evidence search, an optional judge (TypeSafe's Jev)
answers one question: does it name something the district would do, build,
fund, or organize? If the answer is a clear no, Paper Trail doesn't search, and
the commitment counts as having nothing to look for. Without the judge, every
objective, measure, and target is searched. Indicators are never searched.

## Looking for evidence

Evidence comes only from sites a public body publishes itself.

| Term | Meaning |
|---|---|
| Official source | A website or document a public body publishes: the district's site, the city's site, a utility's investment page, or a budget decree. |
| Source registry | The list of official sources Paper Trail may fetch from. It fetches nothing else. |
| Asset owner | The public body that owns what a promise is about. A district doesn't own the water mains, so evidence about them lives on the water utility's site. Paper Trail guesses the owner from the wording; a reviewer can change it. |
| Corpus | An official site's documents, read and indexed ahead of time: council decisions, project pages, tenders, and news. Every evidence search also searches the corpus, so an old council decision can match even when no search engine finds it. |
| Embedding | A list of numbers that represents what a text means. Texts with similar meanings get similar numbers, so "Fák ültetése" can match "utcafa-telepítés befejeződött" ("street tree planting finished") without shared words. |
| Passage | A slice of a fetched page, about 2,400 characters, so a search can point at one paragraph instead of a 200-page report. Also called a chunk. |
| Evidence | A passage that may show whether a commitment was carried out, with the organizations, places, dates, money, and contract numbers it mentions. |
| Link | A suggested match between one commitment and one piece of evidence, with a score and plain-language reasons. Every link starts unreviewed until a person accepts or rejects it. |
| Judge | TypeSafe's Jev, an optional model that answers small yes-or-no questions about each match, such as whether the passage is about the same project. Code turns the answers into a suggested relationship. The judge suggests; a person decides. |

A link's relationship says what kind of connection it is. Paper Trail suggests
one, and the reviewer chooses:

| Relationship | Shown as | Meaning |
|---|---|---|
| `direct_implementation` | direct evidence | The source shows that work on this commitment was carried out, is running, or was formally decided. A plan or a proposal isn't enough. |
| `supporting` | supporting evidence | Useful context that doesn't prove the work was done. |
| `budget` | budget information | A cost, a budget line, or reported spending. |
| `related_but_indirect` | related, but indirect | Related work with a loose connection. |
| `probably_unrelated` | probably unrelated | Nothing useful. |

## What the record shows

A commitment's record is built only from links a person accepted.

| Term | Meaning |
|---|---|
| Status | What accepted "direct evidence" says about the work: announced, planned, in preparation, in progress, or completed. Paper Trail never infers status from a passed deadline. |
| Done | A person said that the whole promise is done. It needs a source confirmed as "direct evidence"; a source that says "completed" isn't enough by itself. |
| City reports progress | Only the city's own progress reports show progress. No independent source confirms it yet. |
| Budget state | Where a money figure sits in the budget cycle: estimated cost, appropriation, amended appropriation, contracted price, final accounts, or reported spending. Paper Trail never adds figures from different states; see [[Accountability-Rules]]. |
| Deadline | The year a promise is due, read from the strategy's own words. "Deadline passed" means the year is over and nobody marked the promise as done, not that nothing was done. |
| Trail | Everything on record for a commitment: accepted evidence, status, money, and audit findings. Also called the paper trail. |
| Gap | Something the trail is missing, such as "No confirmed budget found." A gap isn't an error; it's often the most useful result. |
| Audit finding | A warning the rules raise from accepted evidence, such as money that was appropriated but never proven spent. |

## Words in the app

The app has two views. **Overview** shows what the record says about the whole
strategy, and links to a page for each commitment. **Review** is where people
build that record, through these stages:

| Stage | Meaning |
|---|---|
| To confirm | A candidate waits for a person to decide whether it's a real promise. |
| To search | A commitment waits for an evidence search. |
| To review | A search suggested matches, and a person needs to judge them. |
| Done | Nothing is left to do: the matches are decided, the search found nothing, or there's nothing to look for. |
| Rejected | A person decided it isn't a commitment. |

A few more terms appear in the app:

| Term | Meaning |
|---|---|
| Job | Slow work, such as reading a PDF or searching for evidence, that runs in the background while you keep working. |
| Review key | A shared password for a team. On a deployment that sets one, every change needs it. It isn't a user account. |
| Note | An optional plain-English explanation of an item, written ahead of time by the project's LLM and labeled AI. It never decides anything. |
| Language profile | The word lists and patterns for one language and country, stored in the database: how money is written, which words mean "cancelled," how a deadline is written, who can own the work, and a glossary. Józsefváros uses the `hu` profile. |

## Measuring the models

The extraction model is scored against promises people checked by hand.

| Term | Meaning |
|---|---|
| Gold set | Hand-checked promises: in this PDF, on this page, there's this commitment, quoted like this. The current set has 834 rows from 9 strategies. |
| Recall | The share of gold promises the model finds. |
| Precision | The share of the model's answers that are real promises. |
| F1 | One number that balances recall and precision. |
| Holdout | Documents never used to tune the model, only to test it. Holdout scores are the ones to trust. |

## Next steps

Read [[How-It-Works]] to see these pieces move through the system, or follow
[[Getting-Started]] to run it yourself.
