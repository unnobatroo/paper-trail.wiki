This is the front door of the Paper Trail wiki. It explains, in about five minutes, what the project does, why it exists and where to go next. You don't need to know anything about climate policy, machine learning or databases to read it.

## The question

Cities and districts publish **climate strategies**: long PDF documents full of promises. A Hungarian district might write *"Fák ültetése a kerületben"* ("planting trees in the district") or *"2030-ig 40%-kal csökkentjük a kibocsátást"* ("we cut emissions by 40% by 2030").

A few years later, a simple question is surprisingly hard to answer: **did they actually do it?** The answer is scattered across annual reports, procurement notices, budget decrees and final accounts on a dozen official websites. Checking one promise can take an afternoon, and a strategy can contain hundreds. So mostly nobody checks.

**Paper Trail does the digging, and a person makes every call.** It reads the strategy, pulls out each promise together with the exact sentence it came from, searches the official websites of whoever owns the thing (the district, the city, the water utility...), and lines up the evidence for a human to judge. When nothing turns up, it says so: in accountability work, a missing paper trail *is* the finding.

The first deployment follows Józsefváros, Budapest District VIII. The code itself is general: language and country rules live in the database, not in the source code.

## The 60-second picture

```mermaid
flowchart LR
    PDF["Climate strategy PDF<br/>the promises"] --> READ["Paper Trail reads it<br/>a language model proposes promises,<br/>each with a verbatim quote"]
    READ --> Q1{"A person asks:<br/>is this a real promise?"}
    Q1 -- "no" --> REJ["Rejected"]
    Q1 -- "yes" --> COM["Commitment"]
    COM --> HUNT["Paper Trail searches the<br/>official sources of the asset owner"]
    HUNT --> Q2{"A person asks:<br/>does this passage show it?"}
    Q2 -- "yes" --> TRAIL["Paper trail<br/>evidence, status, money"]
    Q2 -- "nothing found" --> GAP["Gap<br/>shown openly"]
```

Two things in this picture matter more than anything else:

1. **The diamonds are people.** The software never decides by itself whether something is a promise, or whether a document proves the promise was kept. It suggests; a person clicks.
2. **Every arrow keeps its receipt.** A promise always points back to a page and an exact quote in the strategy. A piece of evidence always points to a URL and the passage on that page.

> [!IMPORTANT]
> Nothing enters the public record without a human click. This is enforced in the code *and* in the database's permissions. See [[Accountability-Rules]].

## Who this is for

| You are... | You probably want to... | Start with |
|---|---|---|
| A journalist or researcher | understand what the tool can and can't tell you | [[Concepts]], then [[How-It-Works]] |
| A volunteer reviewer | confirm promises and judge evidence in the workspace | [[Reviewing]] |
| A developer new to the project | run it on your laptop and poke around | [[Getting-Started]], then [[Project-Layout]] |
| An operator | run it on your own server | [[Deployment]], then [[Reference]] |
| Curious about the AI parts | see which models do what, and how well | [[Models]] |

## How this wiki is organised

The pages follow the [Diátaxis](https://diataxis.fr/) idea that different questions need different kinds of pages:

| Kind | Answers | Pages |
|---|---|---|
| **Tutorial** | "teach me by doing" | [[Getting-Started]] |
| **How-to guides** | "how do I do X?" | [[Reviewing]], [[Deployment]], [[Contributing]] |
| **Explanation** | "why is it like this?" | [[Concepts]], [[How-It-Works]], [[Accountability-Rules]], [[Models]] |
| **Reference** | "what exactly is Y?" | [[Reference]], [[Database]], [[Project-Layout]] |

The sidebar groups the pages the same way.

## Facts at a glance

- **What it is:** a Python web app. A FastAPI REST API and a NiceGUI review workspace run in one process on port 8000. Slow work (reading PDFs, searching for evidence) runs as background jobs.
- **Storage:** PostgreSQL with the pgvector extension. Nothing else.
- **Models:** all self-hosted behind one OpenAI-compatible endpoint (in production, Goethe on a GPU server). No paid AI service is needed.
- **License:** GPL-3.0. Repository: [unnobatroo/paper-trail](https://github.com/unnobatroo/paper-trail).

## Next

- New here? Read [[Concepts]]: every term in this wiki, explained with an example.
- Want to see it run? Go to [[Getting-Started]].
