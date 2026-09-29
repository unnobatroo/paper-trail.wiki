# Paper Trail Wiki

**From policy text to implementation evidence.**

Paper Trail reads a municipal climate strategy (the Józsefváros,
Budapest District VIII strategy PDF), extracts the commitments inside it,
searches official municipal sources for evidence that each one was
actually implemented, and lets a **human reviewer** decide what enters
the permanent record.

```mermaid
flowchart LR
    PDF["📄 Climate strategy PDF"] --> EX["Extract candidate<br/>commitments"]
    EX --> R1{{"👤 Human review<br/>confirm / edit / reject"}}
    R1 -->|confirmed| FIND["Search official sources<br/>jozsefvaros.hu · rev8.hu · budapest.hu"]
    FIND --> RANK["Chunk → embed → top-20<br/>→ cross-encoder → top-5"]
    RANK --> R2{{"👤 Human review<br/>accept / reject links"}}
    R2 -->|accepted| TRAIL["📜 Paper Trail<br/>commitments + evidence + gaps"]
```

## What this wiki covers

| Page | For readers who want to know… |
|---|---|
| [[Architecture]] | how the pieces fit together — layers, interfaces, wiring |
| [[Ranking-Pipeline]] | exactly how evidence is found and ranked, stage by stage |
| [[Machine-Learning]] | which models are used, where, and how to swap them |
| [[Data-Layer]] | the database schema, pgvector caches, and storage buckets |
| [[API-Reference]] | every REST endpoint, with shapes |
| [[Development]] | how to set up, run, and test the project locally |
| [[Deployment]] | how to run it for real: Supabase, containers, Streamlit |

## The one rule underneath everything

**Nothing reaches the record without a human clicking Confirm.**

The software proposes — pages, links, status hints, money figures — with
full provenance attached (page number, verbatim excerpt, source URL).
Only a reviewer can accept. Missing evidence is shown as an explicit gap,
never smoothed over with a score or an estimate.

## Quick links

- Repository: [unnobatroo/paper-trail](https://github.com/unnobatroo/paper-trail)
- Live demo: [paper-trail.streamlit.app](https://paper-trail.streamlit.app)
- License: GPL-3.0 · Security: `SECURITY.md` · Contributing: `CONTRIBUTING.md`
