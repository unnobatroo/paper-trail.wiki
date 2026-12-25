This page covers the rules every change must respect, the development loop,
how a change reaches `main`, and the style for code and documentation. You can
contribute code, documentation, or labels without being an expert, but every
change must respect the first section.

## Rules every change must keep

Paper Trail exists to report honestly what a city did and didn't do. A change
that weakens any of these rules isn't merged:

- A person has the last word. The pipeline suggests; nothing enters the record
  until a person accepts it. There's no auto-acceptance, and the worker's
  database login must stay unable to write decisions.
- Every claim is traceable: a page and a verbatim quote for a promise, a URL and
  a passage for evidence. If it can't be quoted, it doesn't count.
- Budget states are never merged or added, currencies are never mixed, and
  numbers are never invented.
- Status comes from the text. "Completed" means a source said so, not that a
  deadline passed. Only a person marks a promise as done.
- Entities, money, status, and audit cues are read from the matched passage,
  never the whole document.
- Anything a machine wrote, such as notes and the judge's answers, is labeled
  as machine-written and never decides anything.

If your idea conflicts with one of these, open an issue before you write code.
[[Accountability-Rules]] explains why each rule exists.

## Set up once

Follow [[Getting-Started]] for the full setup. For testing, you also need a
disposable database:

```sh
make setup
docker run -d --name paper-trail-test -p 127.0.0.1:55433:5432 \
  -e POSTGRES_USER=paper_trail -e POSTGRES_PASSWORD=test-only \
  -e POSTGRES_DB=paper_trail pgvector/pgvector:pg16
export TEST_DATABASE_URL=postgresql://paper_trail:test-only@localhost:55433/paper_trail
uvx pre-commit install        # run the hooks on every commit
```

<!-- prettier-ignore -->
> [!WARNING]
> Never point `TEST_DATABASE_URL` at a database you care about. The suite
> creates and drops databases on that server.

## Run the checks

Run the narrowest useful check first, then widen:

1. Run the test file that covers your change, for example
   `uv run pytest tests/ml/test_extraction.py -q`.
2. Run `make test` for the whole suite.
3. Before you call the work done, run `make check`. It runs the tests, the
   [ty](https://docs.astral.sh/ty/) type checker, the pre-commit hooks (ruff,
   and a check that `uv.lock` matches `pyproject.toml`), the front end's lint,
   tests, and build, [knip](https://knip.dev/) for unused files and
   dependencies, and a check that the generated API types match the API. Stage
   or commit regenerated types first.

If you use Claude Code from inside the repository, a hook runs ruff and ty
before Claude can finish, plus the front end's types and lint when `frontend/`
differs from `main`.

`make fmt` applies the hooks' fixes. `make dev` runs the app at
<http://localhost:8000>.

The suite migrates a template database once per run and gives every test a
fresh copy, so tests never share data. It needs no API keys or network: models
are stubbed and search replays fixtures. Without `TEST_DATABASE_URL`, the run
stops and says so.

CI (`.github/workflows/ci.yml`) runs the same checks on every pull request and
every push to `main`. If `make check` passes locally, CI passes too. The
exception is **Scans**
(`scans.yml`), which reads test files with the real Docling. It runs only when
that code, the package versions, or the job itself change, and `make test`
leaves out its test.

**Images** (`images.yml`) builds the two Docker images when something that goes
into them changes, and loads their code once.

## How a change lands

For anything larger than a typo, open an issue first; agreeing on a direction
costs less before there's code.

1. Branch from `main`, one task per branch. Never commit to `main` directly. If
   a change builds on another, stack the branches and say so in the pull
   request.
2. Keep the diff focused, without unrelated refactors or renames.
3. Add tests: a bug fix comes with a test that failed before the fix, and a
   feature extends the existing test files (`tests/` mirrors `src/`).
4. Change the database only through a new numbered file in `db/sql/` and a new
   Alembic revision. Released files are never edited; see [[Database]].
5. If you add a dependency, run `uv lock` and commit the lock file. Prefer a
   library already in `pyproject.toml`, or a small established one, over
   hand-written code, but don't add a dependency for a few lines. Look for an
   existing helper before you write a parallel one.
6. When behavior changes, update this wiki in the same piece of work.
7. Fill in the pull request template: what changed and why, the honesty
   checklist, and how you tested it.

A maintainer merges after an approving review and green CI.

Some things are deliberately done the hard way. For example, `ml/entities.py`
parses money with regular expressions because it must be exact. Match those
patterns rather than replacing them.

## Code style

Match the file you're in. Ruff enforces the basics: line length 100, sorted
imports, and pyupgrade. Code, identifiers, and comments are in English;
Hungarian belongs in language profiles, test fixtures, and domain strings.

Comments explain why, or warn about a trap. Write them short and lowercase,
without a trailing period, and skip the obvious:

```python
# float, the sdk asks for base64 by default and not every server does it
resp = client.embeddings.create(model=model, input=batch, encoding_format="float")
```

Not like this:

```python
# This line calls the embeddings endpoint and returns the embeddings.
```

## Documentation

The repository keeps only a short README, the agent rules, and the GitHub
community files.
Everything else lives in this wiki. When behavior changes, update the page that
describes it.

To edit the wiki locally, clone it:

```sh
git clone https://github.com/unnobatroo/paper-trail.wiki.git
```

The pages follow the [Diátaxis](https://diataxis.fr/) groups (one tutorial, a
few how-to guides, explanations, and references) and the
[Gemini CLI documentation standards](https://github.com/google-gemini/gemini-cli/blob/main/.gemini/skills/docs-writer/SKILL.md):

- Address the reader as "you," in active voice and present tense. Use
  contractions.
- Start each page, and each section, with a short overview paragraph.
- Use sentence case for headings, and wrap text at 80 characters.
- Use bold only for UI labels, and code font for file names, commands, and API
  elements.
- Use numbered lists for steps and bulleted lists otherwise. Use tables for
  things people look up.
- Define a term the first time you use it, or link to [[Concepts]].
- Use real screenshots of the app (in `images/` in the wiki repository) and
  Mermaid diagrams for flows. Don't draw diagrams with ASCII characters.

## Good first contributions

Contributions don't have to be code:

- Review and label suggestions in a running app. Every label improves the
  model; see [[Models]] and [[Reviewing]].
- Improve organization, place, or money extraction in `ml/entities.py` and
  `ml/ner.py`, with tests.
- Add a language profile for another country: copy
  `tests/fixtures/profiles/en.json`, translate the cue lists and patterns, and
  load it with `maintenance profile import`.
- Fix anything on this wiki that's wrong or unclear.

By contributing, you agree that your work is licensed under GPL-3.0.

## Next steps

To find your way around the code, read [[Project-Layout]]. For every setting and
command, see [[Reference]].
