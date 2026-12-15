This page describes the redesign of the evidence search: learn each official
source once, then match commitments against it, instead of running a web search
per commitment. It's meant to work for any municipality or public body in any
language. Phase 1 is mostly built; the table under [Status](#status) shows what
is and isn't.

## Why the search is changing

A run on Józsefváros in November 2026 (50 commitments; 125 commitment-source
pairs, labeled by an AI model in
`data/eval/discovery-judged-by-claude.jsonl`) showed these problems:

- About one in four sources found was real evidence (33 of 125), one in four
  was related but indirect (32), and half was noise (60): staff pages, job ads,
  cookie banners, bylaws, and the strategy quoting itself.
- 17 of 50 commitments found nothing, mostly because they're goals or visions,
  such as "A2.3 Thematic goal: healthy people," not actions anyone could take.
- The best evidence came from a few official collections: the municipality's
  yearly reports on its climate plan, council decisions, and project pages with
  status and cost.
- A web search per commitment is slow, varies from run to run, and is
  rate-limited.
- Rules on similarity and shared names chose the relationship. That was the
  weakest step, and a reviewer who doesn't read the language can't check it.

## The design

The redesign has five parts:

1. Onboard a source from its URL. Read `robots.txt`, sitemaps, and feeds, and
   collect the site's documents into a corpus: decisions, reports, project
   pages, tenders, and news. Stay polite: obey robots.txt and its crawl delay,
   keep the request rate low, and cap document size.
2. Match against the corpus. Index the corpus once (vectors and a keyword
   index), then retrieve and rerank per commitment. Web search remains for what
   the corpus doesn't hold.
3. Search only checkable commitments. A model marks whether a commitment names
   something that can be done and checked, or is a goal, vision, or heading.
4. Judge with small questions, and decide in code. A decision model (TypeSafe's
   Jev) answers yes-or-no questions about each match: same project or place,
   work done, a decision or contract, only a plan. A table in code turns the
   answers into the relationship. Unsure matches are marked for a closer look,
   and a person still confirms every one.
5. Treat languages as configuration. Retrieval and reranking are multilingual.
   Per language: Postgres stemming for keyword search, the language profile's
   word lists (drafted by a model, checked by a person), and a general
   multilingual model for extraction where no fine-tuned one exists.

## Status

Phase 1 is Józsefváros on the new design.

| Part | State | Notes |
|---|---|---|
| Onboarding | Built (#74) | Lists 33,177 URLs across three sites in about 80 seconds. Reads 18 documents a minute after #73. Navigation pages are skipped; a subdomain is its own site. |
| Corpus matching | Built (#75) | Every search also searches the corpus. Its benefit isn't measured yet: the full corpus since 2021 (about 18,000 documents) hasn't been built. |
| Checkable filter | Built (#76) | Keeps 48 of 50 checkable commitments and skips 28 of 40 that aren't (held out: 17 of 17 and 10 of 13). |
| Judge | Built (#72) | Of the matches it keeps, 94% are useful, against 63% with the reranker alone. |
| Explanations in English | Not built | Unsure answers aren't yet passed to a language model for a written explanation. |
| Keyword stemming | Built (#73) | Beat huSpaCy lemmas on the retrieval benchmark (reranked nDCG@10 0.568 against 0.513) and made indexing about seven times faster. |
| Back-to-back comparison | Not done | Needs the full corpus build. |

## Phases

1. Józsefváros on the new design, measured against the labeled pairs and in a
   back-to-back comparison with the old search.
2. A second city in another language, with a public climate plan and a usable
   website. It must work with configuration only, no code changes.
3. Self-service: add a source (URL) and add a strategy (PDF) in the app.

## Measuring

Every change is scored on a labeled set: for each method, the share of
relevant sources it finds (recall), the share of its matches that are relevant
(precision), and time per search. The AI labels are a start. The measure to
trust is a set of 50 to 100 pairs labeled by people who read the language, such
as sustainability-policy researchers, one per new language.

## Open questions

These questions are still open:

- The judge is a hosted service, so it receives public commitment and passage
  texts. That's acceptable for public documents but remains a deployment
  choice.
- Scanned PDFs need OCR, which a laptop can't run at a city's scale; a server
  can.
- A city's full archive is large (Józsefváros has 11,496 council decisions).
  Corpus building runs as background batches, newest first; about a third of
  what it reads now is job postings and court notices, which the language
  profile's `record_types` decide.
