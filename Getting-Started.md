This is a hands-on tutorial: in about 30 minutes you'll run Paper Trail on your own computer, put a promise in the queue, confirm it, search for evidence and look at the resulting trail. It's for developers and curious non-developers who are comfortable typing commands into a terminal. No GPU, no cloud account and no API keys are needed.

**What you'll learn:**

- how to start the database, the API and the review workspace;
- what the workspace looks like when it's empty and when it's busy;
- the full loop: candidate → commitment → evidence search → reviewed link → trail.

> [!TIP]
> Every term in bold is defined in [[Concepts]]. If you'd rather understand the machine first, read [[How-It-Works]] and come back.

## What you need

| Tool | Why | Check |
|---|---|---|
| git | to download the code | `git --version` |
| Python 3.12 or newer | the app is Python | `python3 --version` |
| [uv](https://docs.astral.sh/uv/) | installs Python packages, runs commands | `uv --version` |
| Docker | runs a throwaway PostgreSQL database | `docker run --rm hello-world` |

## Step 1: get the code

```sh
git clone https://github.com/unnobatroo/paper-trail
cd paper-trail
make setup        # same as: uv sync
```

`make setup` creates a `.venv/` folder with every Python package the app needs.

## Step 2: start a database

Paper Trail keeps everything in **PostgreSQL** with the **pgvector** extension (the part that stores embeddings). The easiest way to get one is a Docker container you can throw away later:

```sh
docker run -d --name paper-trail-db -p 127.0.0.1:55432:5432 \
  -e POSTGRES_USER=paper_trail -e POSTGRES_PASSWORD=dev-only \
  -e POSTGRES_DB=paper_trail pgvector/pgvector:pg16
```

This starts Postgres 16 with pgvector, reachable only from your own machine on port 55432.

## Step 3: tell the app where things are

Settings come from environment variables or from a file called `.env` in the repository root (it's gitignored, so it never gets committed). Start from the example:

```sh
cp .env.example .env
```

The example already points `DATABASE_URL` at the database from step 2. Open `.env` in an editor and change one line:

```sh
# offline stub embedder: no download, but search results are meaningless
EMBED_MODEL=hashing
```

`DATABASE_URL` is the only required setting, and `EMBED_MODEL=hashing` keeps this tutorial light. The GLiNER entity model is off by default in development (`NER=none`); production turns it on. Every setting is listed in [[Reference]].

> [!NOTE]
> With `EMBED_MODEL=hashing`, "similar meaning" is replaced by a word-hashing trick, so evidence ranking is noise. That's fine for learning the workflow. For real results, remove that line: the default is a ~220 MB multilingual model that downloads once into `data/models/`.

## Step 4: create the tables and load a language profile

Two one-time setup commands. Some commands read `DATABASE_URL` only from your shell, not from `.env`, so export it first:

```sh
export DATABASE_URL=postgresql://paper_trail:dev-only@localhost:55432/paper_trail

# create every table (runs the numbered SQL files in db/sql through Alembic)
uv run alembic -c db/alembic.ini upgrade head

# load the Hungarian word lists the rules use
uv run python -m paper_trail.maintenance profile import tests/fixtures/profiles/hu.json
```

The second command should print `imported hu`. The **language profile** tells Paper Trail how Hungarian writes money ("2,5 millió Ft"), which words mean a contract was cancelled, what a procurement number looks like, and so on. Without one, the app still runs but the rules find nothing.

## Step 5: start the app

```sh
make dev
```

This runs `uvicorn paper_trail.ui.main:app` with auto-reload. One process serves both the REST API and the review workspace on port 8000. Open **http://localhost:8000**.

You should see a top bar (Paper Trail, an *English / Hungarian* toggle, a *Glossary* button, an *Ingest* button) and an empty page:

> **Nothing extracted yet**
> Use Ingest in the top bar to read the strategy PDF.

Two other addresses worth a look:

- http://localhost:8000/api/meta shows what this instance runs (embedder, search provider, whether an LLM is configured, whether a review key is needed).
- http://localhost:8000/docs is the interactive API documentation.

> [!TIP]
> Changed `.env`? Stop `make dev` (Ctrl+C) and start it again. Settings are read once at startup.

## Step 6: put a promise in the queue

Normally you'd click **Ingest**, pick a strategy PDF and let the LLM read it. That needs an LLM server. Pick the path that fits you.

### Path A: with an LLM

You need an OpenAI-compatible chat endpoint that supports JSON-schema structured output. The project runs its own model on Goethe (see [[Models]]); other self-hosted servers such as vLLM or llama.cpp's server can work too. Add to `.env`:

```sh
LLM_BASE_URL=http://localhost:8080/v1     # your server
LLM_MODEL=unnobatroo/paper-trail-qwen3-4b-instruct-hu-awq   # or whatever it serves
LLM_API_KEY=                              # if your server wants one
LLM_WINDOW=1                              # one page per call suits small models
```

Then:

1. Put a strategy PDF in `data/source_documents/` (create the folder if needed).
2. Restart `make dev`, click **Ingest**, pick the file, enter a *Title* and *Publisher*, click **Start reading**.
3. The top bar shows a spinner and progress. A long strategy takes minutes. When it's done you'll see "Strategy read. Review the commitments it produced."

If it finds nothing, a warning explains the usual causes: the LLM isn't reachable, or its quotes didn't match the PDF text.

### Path B: no LLM, a practice candidate

Insert one hand-made candidate straight into the database. It plays the part of an LLM answer, receipt included:

```sh
docker exec -i paper-trail-db psql -U paper_trail -d paper_trail <<'SQL'
WITH d AS (
  INSERT INTO documents (title, publisher, url)
  VALUES ('Practice strategy', 'Tutorial', '') RETURNING id)
INSERT INTO candidates (document_id, suggested_type, text, normalized_title,
                        source_page, source_excerpt, excerpt_on_page)
SELECT id, 'measure', 'The district plants 500 new street trees by 2027.',
       'Fák ültetése a kerületben', 31,
       '2027-ig 500 új utcafát ültetünk.', true
FROM d;
SQL
```

`excerpt_on_page = true` is the flag the receipt check would normally set. Reload the browser page.

## Step 7: confirm a commitment

You're now looking at the **workspace**: filter buttons with counts (*All*, *To confirm*, *To search*, ...), a table grouped by kind (*Measures (1)*), and a detail pane on the right.

1. Click the row "Fák ültetése a kerületben". The detail pane shows the type, the stage (*To confirm*), the page, and the quote under **The strategy says**.
2. Read the quote. Is this a promise the municipality made? Yes.
3. Press **c** (or click **Confirm**). A toast says "Confirmed as a commitment."

The row moves to **To search**. You just created a commitment, and only a person can do that.

> [!TIP]
> Before confirming you could open **Edit before confirming** to fix the type or title, or pick a parent commitment ("Part of").

## Step 8: tell Paper Trail where to look

Evidence only comes from **official sources** in the registry. Add the district's website (this command needs `DATABASE_URL` exported, as in step 4):

```sh
uv run python -m paper_trail.maintenance source add https://jozsefvaros.hu/ \
  --publisher "Józsefvárosi Önkormányzat"
```

It prints the registry. `all commitments` in the first column means this source is searched for every commitment, whatever its asset owner.

## Step 9: find evidence

Select the row and press **s** (or click **Find evidence** in the detail pane). A blue bar shows "Finding evidence (1 job)" and progress messages like "Found 6 official pages to check — reading them…".

This step uses the internet: by default it queries DuckDuckGo with `site:jozsefvaros.hu Fák ültetése a kerületben` and downloads the pages it finds. When it finishes you'll get one of two toasts:

- "Search done: N possible matches." The row moves to **To review**.
- "Search done: nothing useful on the official sites." The row stays in **To search**. That's a real outcome, not a failure.

You'll also see a warning "Ranked by text similarity only — no reranker is loaded." Expected: this tutorial runs without a reranker.

## Step 10: judge a match and read the trail

In **To review**, the detail pane lists **Matches to review**. Each card shows a score, a suggested relationship, a link to the source, what the source says about status, and the quoted passage. Open **Details** to see *Why Paper Trail matched it* and pick a relationship.

1. Click the source link and read the passage in context.
2. If it shows trees being planted in the district, click **Confirm**. Otherwise **Reject**.

Once every match is decided and at least one was accepted, the row moves to **Done**. Under **Paper trail** you'll see the accepted evidence grouped (Implementation, Supporting, Budget...), an *Asset owner* picker, and a **Still missing** card listing the gaps, for example "No confirmed budget found."

With the hashing embedder the matches are probably nonsense, so rejecting them all is the right call. The row then goes back to *To search*.

## Step 11: clean up

```sh
# erase machine output but keep your decisions (dry run first, then for real)
uv run python -m paper_trail.maintenance reset
uv run python -m paper_trail.maintenance reset --yes

# or throw the whole database away
docker rm -f paper-trail-db
```

## What you did

You ran the whole loop: a candidate with a receipt, a human confirmation that created a commitment, an evidence search limited to an official source, and a human judgement that turned a suggestion into a trail entry, or left a gap.

## Next

- Learn the workspace properly, shortcuts and bulk actions included: [[Reviewing]].
- Run the tests and make a change: [[Contributing]].
- Run it for real on a server: [[Deployment]].
