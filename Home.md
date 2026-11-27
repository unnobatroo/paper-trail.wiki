Cities publish climate strategies, which are long PDFs full of promises. A Budapest district might write *"Fák ültetése a kerületben"* ("planting trees in the district") or *"2030-ig 40%-kal csökkentjük a kibocsátást"* ("we'll cut emissions by 40% by 2030"). A few years later somebody asks the obvious question, did they actually do it, and it turns out nobody can answer quickly. The answer is spread over annual reports, procurement notices, budget decrees and final accounts on a dozen official websites. Checking one promise can eat an afternoon, a strategy has hundreds of them, and so in practice nobody checks.

Paper Trail does that digging for you, but it never makes the call. It reads the strategy and pulls out each promise along with the exact sentence it came from. Then it searches the official websites of whoever actually owns the thing (the district, the city, the water utility and so on) and lines up whatever it finds for a person to judge. When it finds nothing, it says so out loud, because in accountability work a missing paper trail is often the actual story.

The first deployment follows Józsefváros, Budapest's District VIII. The code isn't tied to it, though. Everything specific to a language or a country lives in the database, so pointing Paper Trail at another city is mostly a data job.

## The whole thing in one picture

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

The diamonds are people, and if you remember one thing from this page, make it that. The software suggests what might be a promise and which document might prove it was kept, but a person clicks every time. The other thing to notice is that every arrow keeps its receipt. A promise always points back to a page and an exact quote in the strategy, and a piece of evidence always points to a URL and the passage on that page, so anyone can go and check for themselves.

The "a person clicks" part isn't just a habit, either. It's enforced twice, once in the code and once in the database's permissions, so even a buggy background worker can't sneak something onto the record. [[Accountability-Rules]] explains how that works.

## Where to go from here

That depends on why you're here. If you're a journalist or researcher wondering what the tool can and can't tell you, read [[Concepts]] and then [[How-It-Works]]. If you're a volunteer reviewer who'll be confirming promises and judging evidence, [[Reviewing]] is your page. Developers new to the project usually want [[Getting-Started]], which gets it running on a laptop in about half an hour, and then [[Project-Layout]]. If you're putting it on your own server, read [[Deployment]] and keep [[Reference]] open next to it. And if you mostly care about the AI side, [[Models]] covers which model does what and how well it does it.

The sidebar groups the pages by the kind of question they answer. There's one tutorial that teaches by doing, a few how-to guides for specific jobs, some explanation pages about why things are built the way they are, and a few reference pages for looking things up.

## Quick facts

Paper Trail is a Python web app. A FastAPI REST API serves a React review app (built from `frontend/`) from one process on port 8000, and anything slow, like reading a PDF or searching for evidence, runs as a background job. All the data lives in PostgreSQL with the pgvector extension, and there's no other store. Every model is self-hosted behind one OpenAI-compatible endpoint (in production that's Goethe on a GPU server), so you don't need a paid AI service. The code is GPL-3.0 and lives at [unnobatroo/paper-trail](https://github.com/unnobatroo/paper-trail), and the Józsefváros instance is live at https://paper-trail.jismailov.com. A read-only public demo is at https://paper-trail-demo.vercel.app (see [[Deployment]]).

If this is your first visit, head to [[Concepts]] next. It explains every term the rest of the wiki uses, so the other pages will read a lot easier afterwards.
