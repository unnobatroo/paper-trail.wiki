This is the how-to guide for changing Paper Trail: the rules every change must respect, the development loop, how a change gets from your machine into `main`, and the house style. It's for anyone who wants to contribute code, documentation or labels. You don't need to be an expert; you do need to care about the first section.

**What you'll learn:** the non-negotiable rules, how to run the tests, what CI checks, how branches and pull requests work here, and how to write comments and docs the way the project does.

## Rules that aren't negotiable

Paper Trail exists to be honest about what a city *didn't* do. A change that weakens any of these won't be merged:

- **A human has the last word.** The pipeline suggests; nothing enters the record without a person accepting it. No auto-acceptance, ever, and the worker's database login must stay unable to write decisions.
- **Every claim can be traced.** Page and verbatim quote for a promise; URL and passage for evidence. If it can't be quoted, it doesn't count.
- **Money stays as written.** Budget states are never merged or summed, currencies are never mixed, numbers are never invented.
- **Status comes from the text.** "Completed" means a source says so, not that a deadline passed.
- **Judge the passage, not the document.** Entities, money, status and audit cues are read from the matched passage only.
- **Machine text is labelled.** Notes and translations are marked as machine-written and never decide anything.

If an idea sits awkwardly with one of these, open an issue first. [[Accountability-Rules]] explains why each one exists.

## The development loop

Set up once ([[Getting-Started]] has the details):

```sh
make setup
docker run -d --name paper-trail-test -p 127.0.0.1:55433:5432 \
  -e POSTGRES_USER=paper_trail -e POSTGRES_PASSWORD=test-only \
  -e POSTGRES_DB=paper_trail pgvector/pgvector:pg16
export TEST_DATABASE_URL=postgresql://paper_trail:test-only@localhost:55433/paper_trail
uvx pre-commit install        # run the hooks on every commit
```

Then, while you work:

| Command | When |
|---|---|
| `uv run pytest tests/ml/test_extraction.py -q` | the narrowest test file that covers your change, first |
| `make test` | the whole suite |
| `make check` | before you call it done: the tests, then the pre-commit hooks (ruff lint with fixes, `uv.lock` in sync with `pyproject.toml`) |
| `make fmt` | let the hooks fix what they can |
| `make dev` | try it in the browser at http://localhost:8000 |

**About the tests.** They need one thing: `TEST_DATABASE_URL`, an owner login on a **throwaway** pgvector server. The suite migrates a template database once per run and gives every test its own fresh copy, so tests never see each other's data. It needs no API keys and no network: models are stubbed, search replays fixtures. Without `TEST_DATABASE_URL` the run stops immediately and tells you to set it. A test that only passes with the real strategy PDF skips itself when the file isn't there.

> [!WARNING]
> Never point `TEST_DATABASE_URL` at a database you care about. The suite creates and drops databases on that server.

**CI** (`.github/workflows/ci.yml`) runs two jobs on every pull request and every push to `main`: the pre-commit hooks, and `uv run pytest -q` against a pgvector service container. `make check` runs the same things locally.

## How changes land

1. **Beyond a typo, open an issue first.** Agreeing on direction is cheaper before there's code.
2. **One task, one branch, one pull request.** Branch from `main`; never commit to `main` directly. When one change builds on another, stack the second branch on the first and say so in the PR.
3. **Keep the diff focused.** No unrelated refactors, no drive-by renames.
4. **Bug fixes come with a test** that failed before the fix. Features extend the existing test files where they fit (`tests/` mirrors `src/`).
5. **Database changes** are a new numbered file in `db/sql/` plus a new Alembic revision in `db/alembic/versions/`. Released files are never edited ([[Database]]).
6. **Added a dependency?** Run `uv lock` and commit the lock file. Prefer a well-maintained library already in `pyproject.toml`, or a small established one, over hand-rolled code. Don't add a dependency for something a few lines can do.
7. **Reuse before inventing.** Look for the existing helper in `services/`, `repositories/`, `ml/` or `ui/` before writing a parallel one. There are deliberate exceptions (money is parsed with regular expressions in `ml/entities.py` because it must be exact); match them rather than "fixing" them.
8. **Behaviour changed? Update this wiki** in the same piece of work (see below).
9. **Fill in the PR template**: what and why, the honesty checklist, and how you tested it.
10. **Review, then merge.** A pull request is merged after an approving review and green CI, by a maintainer.

## Style

**Code.** Match the file you're in. Ruff enforces the basics (line length 100, imports sorted, pyupgrade). Code, identifiers and comments are in English; Hungarian belongs in language profiles, test fixtures and domain strings.

**Comments** are short notes on *why*, or a gotcha, written like a person jotting them down: lowercase, no trailing period, casual is fine, skip the obvious. No "This function returns..." ceremony.

```python
# float, the sdk asks for base64 by default and not every server does it
resp = client.embeddings.create(model=model, input=batch, encoding_format="float")
```

Not:

```python
# This line calls the embeddings endpoint and returns the embeddings.
```

## Documentation lives here

The repository keeps no documentation beyond a short README and the GitHub community files. Everything else is this wiki. When behaviour changes, update the page that describes it. Deployment data (sources, domains, streets) never goes into the repository either; it belongs in the database or an untracked `.env`.

To edit the wiki locally:

```sh
git clone https://github.com/unnobatroo/paper-trail.wiki.git
```

Pages follow [Diátaxis](https://diataxis.fr/): tutorial, how-to, explanation, reference. Each page opens with what it's for and who it's for, defines new terms (or links to [[Concepts]]), uses examples, and ends with *Next* links. Diagrams are Mermaid code blocks, which GitHub renders.

## Good first contributions

- **Review and label** suggestions in a running workspace. Labels improve the model ([[Models]], [[Reviewing]]).
- **Improve organisation, place or money extraction** in `ml/entities.py` or `ml/ner.py`, with tests.
- **Add a language profile** for another country's documents: copy `tests/fixtures/profiles/en.json`, translate the cue lists and patterns, and load it with `maintenance profile import`.
- **Fix anything on this wiki** that's wrong or unclear.

By contributing you agree that your work is licensed under GPL-3.0.

## Next

- Where things are: [[Project-Layout]].
- Every setting and command: [[Reference]].
