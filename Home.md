Paper Trail checks a city's climate strategy against the public record. It
reads the strategy, lists every promise with the sentence it comes from, and
searches the official websites for evidence that the work happened. A person
confirms every promise and every piece of evidence before it counts.

## The problem it solves

A climate strategy is a long PDF with hundreds of promises, such as "planting
trees in the district" or "cutting emissions by 40% by 2030." Years later,
answering whether a promise was kept means reading annual reports, procurement
notices, budget decrees, and council decisions across several websites. One
promise can take an afternoon, so in practice nobody checks.

Paper Trail does the searching and leaves the judgment to people. When it
finds nothing, it reports a gap, because a missing paper trail is often the
finding that matters.

## How it works

Paper Trail alternates between machine steps and human checks. The machine
proposes; a person decides.

```mermaid
flowchart LR
    PDF["Climate strategy PDF"] --> READ["A language model proposes<br/>promises, each with a quote"]
    READ --> Q1{"A person asks:<br/>is this a real promise?"}
    Q1 -- "no" --> REJ["Rejected"]
    Q1 -- "yes" --> COM["Commitment"]
    COM --> HUNT["Search the official sources<br/>of whoever owns the work"]
    HUNT --> Q2{"A person asks:<br/>does this passage show it?"}
    Q2 -- "yes" --> TRAIL["Paper trail:<br/>evidence, status, money"]
    Q2 -- "nothing found" --> GAP["Gap, reported as one"]
```

Every step keeps its source. A promise points to a page and an exact quote in
the strategy; a piece of evidence points to a URL and a passage. Anyone can
check either in a few seconds.

The human checks aren't a convention. The code and the database permissions
both enforce them, so a background process can't add anything to the record on
its own. [[Accountability-Rules]] explains how.

## Where to start

The right page depends on what you want to do:

- To understand what the tool can and can't tell you, read [[Concepts]], then
  [[How-It-Works]].
- To review promises and evidence, read [[Reviewing]].
- To run it on your computer, follow [[Getting-Started]] (about 30 minutes),
  then read [[Project-Layout]].
- To update the public demo, read [[Deployment]].
- To see which models it uses and how well they perform, read [[Models]].

## Facts at a glance

The project is a Python web app with a React front end.

| Topic | Details |
|---|---|
| Stack | FastAPI serves the REST API and the app from one process on port 8000. Slow work, such as reading a PDF or searching for evidence, runs as background jobs. |
| Data | PostgreSQL with the pgvector extension holds everything, including the job queue. |
| Models | Open models that run on your own or a rented machine. The app reaches them through the OpenAI-style API. An optional judge, TypeSafe's Jev, is a hosted service. You can run the app without any of them. |
| Cities | Józsefváros, District VIII of Budapest, is the first. A second one, Münster in Germany, is started but not reviewed yet. Language and country rules live in the database, so a new city needs data, not code. |
| License | GPL-3.0, at [unnobatroo/paper-trail](https://github.com/unnobatroo/paper-trail). |
| Demo | A read-only demo with the Józsefváros strategy runs at <https://paper-trail-demo.vercel.app>. |

## Next steps

Read [[Concepts]]. It defines every term the other pages use.
