Thanks for wanting to help. Paper Trail exists to be honest about what a
city *didn't* do. Everything else is negotiable; that isn't.

## Rules that aren't negotiable

A change that weakens any of these won't be merged:

- **A human has the last word.** The pipeline suggests; nothing enters the
  record without a person accepting it. No auto-acceptance, ever, and the
  worker's database role must stay unable to write decisions.
- **Every claim can be traced.** Page, verbatim excerpt, source URL. If it
  can't be quoted, it doesn't count.
- **Money stays as written.** Budget states are never merged or summed
  across kinds, and numbers are never made up.
- **Status comes from the text.** "Completed" means the source says so, not
  that the deadline passed.
- **Judge the passage, not the document.** Entities, money, status and
  audit cues are read from the matched passage only.
- **Tests run offline.** No keys, no network.

If an idea sits awkwardly with one of these, open an issue first.

## How changes land

1. Beyond a typo, open an issue first; agreeing on direction is cheaper
   before there's code.
2. Branch from `main`, keep the diff focused.
3. Bug fixes come with a test that failed before; features extend existing
   test files where they fit.
4. New backends go behind the existing interfaces: storage ports in
   `repositories/ports.py`, `EmbeddingProvider`, `Reranker`, `Extractor`,
   `DocumentParser`, `SearchProvider`. Services never import a concrete
   backend.
5. Database changes are a new numbered file in `db/sql/` plus an Alembic
   revision; released files are never edited.
6. Changed an API model? Regenerate the frontend types ([[Running]]).
7. `make check` must be green. Added a dependency? `uv lock`.
8. Behaviour changes update this wiki, not markdown in the repository.

## Style

Match the file you're in. Comments are short notes on why, lowercase,
casual is fine; skip the obvious. Code and comments in English; Hungarian
stays in language profiles, fixtures and domain strings. Reuse existing
components and utilities, prefer an established library over hand-rolled
code, and don't add a dependency for something a few lines can do.

## Good first contributions

- Review and label suggestions; labels improve the model ([[Models]]).
- Improve organisation, place or money extraction in `ml/entities.py`, with
  tests.
- Add a language profile in `ml/lang.py` for another country's documents.
- Fix anything on this wiki directly.

By contributing you agree your work is licensed under GPL-3.0.
