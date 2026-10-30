This page is the vocabulary of Paper Trail. Every term the rest of the wiki uses is defined here once, in plain words, with an example. Read it top to bottom the first time (the terms build on each other), then come back when a word on another page is unclear.

Throughout the page we follow one made-up but realistic promise from a Hungarian district's climate strategy:

> *"Fák ültetése a kerületben: 2027-ig 500 új utcafát ültetünk."*
> ("Planting trees in the district: by 2027 we plant 500 new street trees.")

## The big picture in one diagram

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

## Documents and promises

**Strategy document.** The PDF a municipality publishes to say what it will do about climate change. *Example: Józsefváros's 2021 climate strategy.* Paper Trail records its title, publisher and official URL in the `documents` table.

**Page.** One page of the PDF, turned into plain text. Pages matter because every promise is tied to the page it came from, so a reader can open the PDF at that page and check. *Example: page 31.*

**LLM (large language model).** A program trained on huge amounts of text that can read a page and answer questions about it. Paper Trail uses a small one (4 billion parameters) that it runs itself; see [[Models]]. It is good at spotting promises and bad at being trusted, which is why everything it says gets checked.

**Candidate.** Something the LLM *thinks* is a promise. It is only a suggestion and waits in a queue for a person. *Example: a candidate titled "Fák ültetése a kerületben", type `measure`, page 31.*

**Receipt.** The exact quote a candidate came from, and the proof it is really there. The LLM must quote the page word for word; Paper Trail then searches the page text for that quote. If the quote isn't on the page, the candidate is thrown away. *Example: the receipt "2027-ig 500 új utcafát ültetünk" found on page 31.*

> [!NOTE]
> Why so strict? LLMs sometimes invent plausible text ("hallucinate"). A receipt turns "the model says the strategy promises X" into "here is the sentence, go look". See [[How-It-Works]].

**Commitment.** A candidate a person has confirmed: yes, this municipality really promised this. Only a human click creates a commitment. *Example: commitment #12, "Fák ültetése a kerületben".* Commitments can nest: a measure can be "part of" an objective.

**Objective, measure, target, indicator.** The four kinds of commitment, matching how strategies are usually written:

| Kind | Meaning | Example |
|---|---|---|
| objective | a goal, often with a code like `M1` | "M1 Greener streets" |
| measure | a concrete action | "M1.2 Planting trees in the district" |
| target | a number to hit by a date | "500 new street trees by 2027" |
| indicator | how progress will be measured | "number of trees planted per year" |

Paper Trail searches for evidence on objectives, measures and targets. Indicators are recorded but not searched, because they describe measurement, not work.

**Code.** The label a strategy prints in front of a heading, like `M1.2` or `1.01`. Paper Trail keeps a code only if the page really prints it (the model sometimes invents codes).

## Evidence

**Official source.** A website or document that the municipality, or another public body, publishes itself: the district's site, the city's site, a utility's investment page, a budget decree. Paper Trail only fetches pages from sources on its list, the **source registry** (the `official_sources` table). *Example: `https://jozsefvaros.hu/`.*

**Asset owner (jurisdiction).** Who owns the thing the promise is about. A district doesn't own the water mains, so evidence about water mains lives on the water utility's site. Each commitment has an owner, guessed from its wording and changeable by the reviewer. The five owners are: district municipality, city government, water utility, district heating, national government.

**Embedding.** A list of numbers that represents the meaning of a text, so that texts with similar meaning get similar numbers. It lets Paper Trail find "utcafa-telepítés befejeződött" ("street tree planting finished") when searching for "Fák ültetése", even though the words differ.

**pgvector.** An extension to the PostgreSQL database that stores embeddings and finds the nearest ones quickly. It's how Paper Trail searches thousands of passages at once.

**Passage (chunk).** A piece of a fetched web page or PDF, about 2,400 characters. Pages are cut into passages so the search can point at the exact paragraph that matters, not a 200-page report.

**Evidence.** A passage from an official source that might show a commitment was (or wasn't) carried out. *Example: a 2024 district news page saying "a Kálvária téren 120 fát ültettünk" ("we planted 120 trees on Kálvária Square").* Evidence also records what the passage mentions: organisations, places, dates, money, contract numbers.

**Link.** A suggested connection between one commitment and one piece of evidence, with a score and plain-language reasons ("the text is a close match; same place: Kálvária tér"). Every link starts as `unreviewed`. A person accepts or rejects it.

**Relationship.** What kind of connection a link is. The machine suggests one; the reviewer picks the final one:

| Relationship | In the UI | Means |
|---|---|---|
| `direct_implementation` | evidence it happened | the source documents work on this very commitment |
| `supporting` | supporting evidence | relevant context, doesn't prove implementation |
| `budget` | budget information | a cost, a budget line, reported spending |
| `related_but_indirect` | related, but indirect | related work, loose connection |
| `probably_unrelated` | probably unrelated | no useful connection |

**Status.** What an accepted, direct-implementation source *says* about the work: announced, planned, in preparation, in progress, completed. Paper Trail never infers status from a deadline passing. "Completed" means a source says so.

**Budget state.** Which stage of the money cycle a figure comes from: estimated cost, appropriation, amended appropriation, contracted price, final accounts, or merely reported spending. These are never added together. See [[Accountability-Rules]].

## The result

**Trail (paper trail).** Everything verified about a commitment: its accepted evidence, the status the sources report, the money on record and any audit findings.

**Gap.** Something the trail is missing, stated openly. *Examples: "No implementation evidence found yet.", "No confirmed budget found.", "No measurable target was stated."* A gap is not an error. It's often the most important output.

**Audit finding.** A warning the rules raise from accepted evidence. *Example: "Money was appropriated but no final accounts figure or completion certificate confirms it was spent."*

## Working in the tool

**Stage.** Where a commitment is in the pipeline, shown in the workspace:

| Stage | Means |
|---|---|
| To confirm | a candidate is waiting: is it a real promise? |
| To search | confirmed, no evidence search has found anything to review yet |
| To review | the search suggested matches, a person must judge them |
| Done | nothing left to do (evidence accepted, or an indicator) |
| Rejected | a person said it's not a commitment |

**Job.** A slow piece of work (reading a PDF, searching for evidence) that runs in the background while you keep working. The workspace shows its progress.

**Review key.** A shared password for a deployment. If one is set, every change (confirm, reject, start a search) needs it. You type it once per browser. It's a simple gate, not a user account system.

**Note.** An optional plain-English explanation of a queue item written by the project's own LLM, plus a suggestion (accept, reject, unsure). It's always labelled "AI" and never decides anything. It helps reviewers who don't read Hungarian.

**Language profile.** The word lists and patterns for one language and country, stored in the database: which words mean "cancelled" or "amended", how money is written ("2,5 millió Ft"), what a procurement number looks like, which fact-sheet labels ("Időtáv", "Felelős") are not promises, plus a glossary for the UI. Swapping the profile is how Paper Trail moves to another country. *Example: the `hu` profile.*

## Measuring the model

**Gold set.** A list of promises that people have checked by hand, used as the answer key to measure the LLM. Each row says: in this PDF, on this page, there is this commitment, quoted like this. *Example: 834 rows from 9 strategies.*

**Recall and precision.** Recall: of the promises in the gold set, how many did the model find? Precision: of what the model returned, how much was a real promise? A model that returns everything has perfect recall and terrible precision. **F1** combines the two into one number.

**Holdout.** Documents that are never used to tune or train the model, only to test it. A model that only learned one city's layout scores well on its training documents and badly on holdout ones, so holdout is the honest number.

## Next

- See how these pieces move through the system: [[How-It-Works]].
- Try them yourself: [[Getting-Started]].
