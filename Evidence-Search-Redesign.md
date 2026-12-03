# Evidence search redesign (proposal)

Status: **proposal**, nothing here is built yet. It replaces "a web search per commitment" with "learn the official sources once, then match commitments against them", and it is meant to work for any municipality or public body in any language: point the platform at a website, give it a strategy PDF.

## Why

Measured on the Józsefváros run (November 2026, 50 commitments, 125 commitment–source pairs judged one by one; the labels are an AI's, marked as such in `data/eval/discovery-judged-by-claude.jsonl`):

- about **1 in 4** sources found was real evidence (33 of 125), **1 in 4** related but indirect (32), and **half was noise** (60): staff pages, job ads, cookie banners, bylaws, the strategy quoting itself
- **17 of 50** commitments found nothing at all, mostly because they are goals or visions ("A2.3 Thematic goal: healthy people"), not something anyone could have done
- the best evidence came from a few official collections: the municipality's own yearly reports on its climate action plan, council decisions, and project pages with status and cost
- a search engine per commitment is slow, differs run to run, and rate-limits us; matches built up over repeated runs, which made old and new hard to compare
- choosing the relationship (evidence it happened, supporting, budget, indirect, unrelated) is done by rules on similarity and shared names: the weakest step, and a reviewer who doesn't read the language can't check it

## The design

1. **Onboard a source from its URL.** Read `robots.txt`, its sitemaps, feeds and any public content API (WordPress, Drupal and similar), and collect the site's documents into a corpus: decisions, reports, project pages, tenders, news. Polite: robots.txt, a low request rate, a size cap. A multilingual model labels each document's kind, so nothing depends on one site's folder names.
2. **Match against the corpus, not the web.** Index the corpus once (meaning vectors plus a keyword index), then retrieve and rerank per commitment. Web search remains an optional fallback for what the corpus doesn't hold.
3. **Search only checkable commitments.** A model marks what was read from a strategy as a commitment (something that can be done and checked) or a goal, vision or heading. Only commitments are searched.
4. **Judge with atomic questions, decide in code, explain in English.** A decision model (TypeSafe's Jev) answers small, observable questions about the commitment and the passage, each a yes/no probability: does the passage name the same project or place? does it report work done? does it decide or fund it? is it only a plan, an idea or a proposal? A table in code turns those answers into the relationship (evidence it happened, supporting, budget, indirect, unrelated), so the rule is visible and testable, and answers between the thresholds (0.3 to 0.7) go to a language model, which also writes a short explanation in English with the quote translated. A person still confirms; nothing is evidence until they do.
5. **Languages are configuration.** Retrieval and reranking are multilingual already. Per language: Postgres stemming for keyword search (it beat huSpaCy lemmas on the Hungarian benchmark, and costs nothing to index); the language profile's word lists drafted by a model and checked by a person; strategy extraction by a general multilingual model where no fine-tuned one exists.

## Phases

1. **Józsefváros on the new design**: onboarding, corpus matching, the checkable-commitment filter, the judge with English explanations; measured against the 125 labelled pairs and a fair back-to-back comparison with today's search.
2. **A second city in another language**, with a public climate plan and a reasonable website: it must work without code changes, only configuration.
3. **Self-service**: "add a source (URL)" and "add a strategy (PDF)" in the app.

## Measuring

Every change is scored on a labelled set: per method, how many of the relevant sources it finds (recall), how many of its matches are relevant (precision), and time per search. The AI labels are a start; a set of 50–100 pairs labelled by people who read the language (for example sustainability-policy researchers) is the yardstick to trust, one per new language.

## Open questions

- the judge as a hosted service sends public commitment and passage texts outside; fine for public documents, still a deployment choice
- scanned PDFs need OCR, which a laptop can't run at a city's scale; a server can
- a city's full archive is large (Józsefváros: 11,496 council decisions): corpus building runs as a background job with a cap, newest first
