In this tutorial, you run Paper Trail on your computer and take one promise
through the whole loop: you put it in the queue, confirm it, search for
evidence, and read the trail. It takes about 30 minutes and needs no GPU, cloud
account, or API key. For the terms, see [[Concepts]].

## Before you begin

You need five tools. Each line shows a command that checks the tool is
installed.

- git, to download the code: `git --version`
- Python 3.12 or later: `python3 --version`
- [uv](https://docs.astral.sh/uv/), which installs packages and runs commands:
  `uv --version`
- Docker, which runs a disposable database: `docker run --rm hello-world`
- Node 22, which builds the app's front end: `node --version`

## Step 1: Get the code

Clone the repository and install its Python packages:

```sh
git clone https://github.com/unnobatroo/paper-trail
cd paper-trail
make setup        # runs uv sync
```

`make setup` creates a `.venv/` folder with every package the app needs.

## Step 2: Start a database

Paper Trail stores everything in PostgreSQL with the pgvector extension. Start
a disposable one in Docker:

```sh
docker run -d --name paper-trail-db -p 127.0.0.1:55432:5432 \
  -e POSTGRES_USER=paper_trail -e POSTGRES_PASSWORD=dev-only \
  -e POSTGRES_DB=paper_trail pgvector/pgvector:pg16
```

This runs Postgres 16 on port 55432, reachable only from your computer.

## Step 3: Configure the app

The app reads its settings from environment variables or from a `.env` file in
the repository root. Git ignores `.env`, so it never ends up in a commit.

1. Copy the example file:

   ```sh
   cp .env.example .env
   ```

2. Open `.env` and add this line:

   ```sh
   # offline stub embedder: no download, but search results are meaningless
   EMBED_MODEL=hashing
   ```

The example already points `DATABASE_URL`, the only required setting, at the
database from step 2. The `hashing` embedder keeps the tutorial light, but it
turns evidence ranking into noise. To get real results later, delete the line;
the app then downloads a 220 MB multilingual model once into `data/models/`.
[[Reference]] lists every setting.

## Step 4: Create the tables and load a language profile

Two setup commands prepare the database. They read `DATABASE_URL` from your
shell, not from `.env`, so export it first:

```sh
export DATABASE_URL=postgresql://paper_trail:dev-only@localhost:55432/paper_trail

# create every table
uv run alembic -c db/alembic.ini upgrade head

# load the Hungarian word lists the rules use
uv run python -m paper_trail.maintenance profile import tests/fixtures/profiles/hu.json
```

The second command prints `imported hu`. The language profile tells Paper Trail
how Hungarian writes money ("2,5 millió Ft"), which words mean a contract was
cancelled, and how a deadline is written. Without one, the rules find nothing.

## Step 5: Start the app

Build the front end once, then start the API:

```sh
make frontend-build
make dev
```

`make dev` runs the API with auto-reload on port 8000 and serves the app. Open
<http://localhost:8000>.

On a first visit, a short introduction opens. Choose **Skip** for now; you can
reopen it, and a guided tour, from **Help** at any time. Behind it is the
**Overview**, which reports that nothing is confirmed yet.

Two other addresses are useful:

- <http://localhost:8000/api/meta> shows what this instance runs: the embedder,
  the search provider, whether an LLM is configured, and whether a review key
  is required.
- <http://localhost:8000/docs> is the interactive API documentation.

Settings are read only at startup. After you change `.env`, stop `make dev`
with Ctrl+C and start it again.

<!-- prettier-ignore -->
> [!TIP]
> To work on the front end, run `make frontend-dev` in a second terminal and
> open the Vite dev server. It forwards `/api` to port 8000 and reloads on every
> edit.

## Step 6: Put a promise in the queue

Normally, you choose **Ingest**, pick a strategy PDF, and let an LLM read it.
If you have an LLM server, follow option A. If you don't, option B adds a
practice candidate by hand.

### Option A: With an LLM

You need an OpenAI-compatible chat endpoint that supports JSON-schema output,
such as vLLM or the llama.cpp server.

1. Add your server to `.env`:

   ```sh
   LLM_BASE_URL=http://localhost:8080/v1
   LLM_MODEL=jismailov/paper-trail-extract-4b   # or the model your server runs
   LLM_API_KEY=                                 # if your server needs one
   LLM_WINDOW=1                                 # one page per call suits small models
   ```

2. Put a strategy PDF in `data/source_documents/` and restart `make dev`.
3. Choose **Ingest** in the header. Pick the file, enter a **Title** and a
   **Publisher**, and choose **Start reading**.

The header shows progress while the job runs; a long strategy takes a few
minutes. When it finishes, a message says "Strategy read. Review the
commitments it produced." If it finds nothing, the message names the usual
causes: the LLM isn't reachable, or its quotes didn't match the PDF.

### Option B: Without an LLM

Insert one candidate into the database. It stands in for an LLM answer,
receipt included:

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

`excerpt_on_page = true` is the flag the receipt check normally sets. Reload the
browser to see the candidate.

## Step 7: Confirm a commitment

Choose **Review** at the top. The stage tabs show **To confirm**, **To search**,
**To review**, and **Done**, each with a count. The list shows your candidate,
and the pane beside it shows its page and quote.

![The Review view in To confirm, with a candidate selected and its quote and page shown beside the list](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/confirm.png)

1. Select "Fák ültetése a kerületben."
2. Read the quote, and decide whether the municipality made this promise. It
   did.
3. Press `c`, or choose **Confirm**.

A message says "Confirmed as a commitment," and the row moves to **To search**.
It also has its own page now; open it from
**Overview**. Only a person can create a commitment. To fix the type or title first, or to
place the commitment under a parent, choose **Edit**, make the changes, and
choose **Save as commitment**.

## Step 8: Add an official source

Evidence comes only from official sources in the registry, which is empty.
With `DATABASE_URL` exported as in step 4, add the district's website:

```sh
uv run python -m paper_trail.maintenance source add https://jozsefvaros.hu/ \
  --publisher "Józsefvárosi Önkormányzat"
```

The command prints the registry. `all commitments` in the first column means
the source is searched for every commitment, whoever owns the work.

## Step 9: Find evidence

Select the row in **To search** and press `s`, or choose **Find evidence**. The
header shows "Finding evidence (1 job)" and progress messages.

This step uses the internet: by default, it asks DuckDuckGo for
`site:jozsefvaros.hu Fák ültetése a kerületben` and downloads the results. When
it finishes, one of two messages appears:

- "Search done: N possible matches." The row moves to **To review**.
- "Search done: nothing useful on the official sites." The row moves to
  **Done**. Finding nothing is a real result, not a failure.

You may also see "Ranked by text similarity only — no reranker is loaded."
That's expected: this setup has no reranker.

## Step 10: Judge a match and read the trail

**To review** lists one row per suggested match. Selecting a match shows what
the strategy promised beside what the source says, and the five relationships
to choose from.

![Reviewing a match: the strategy's promise beside the source's passage, with the five relationships and the Confirm match and Reject buttons](https://raw.githubusercontent.com/wiki/unnobatroo/paper-trail/images/match-card.png)

1. Open the source link and read the passage in context.
2. If it shows trees being planted in the district, choose the relationship
   and **Confirm match**. Otherwise, choose **Reject**.

With the `hashing` embedder, the matches are almost certainly unrelated, so
rejecting them is correct here. When at least one match is accepted, the
commitment's **Paper trail** shows the accepted evidence by kind, the
**Asset owner**, and **Still missing** with the gaps, such as "No confirmed
budget found."

Choose **Overview** to see the result at the level of the whole strategy.

## Step 11: Clean up

Erase the machine output but keep your decisions, or remove the database:

```sh
# dry run first, then for real
uv run python -m paper_trail.maintenance reset
uv run python -m paper_trail.maintenance reset --yes

# or remove the database entirely
docker rm -f paper-trail-db
```

## Later: update your copy

After new code lands, install, migrate, and build again. Import the language
profile too, because new features can add to it. Export `DATABASE_URL` first, as
in step 4:

```sh
git pull
make setup
uv run alembic -c db/alembic.ini upgrade head
uv run python -m paper_trail.maintenance profile import tests/fixtures/profiles/hu.json
make frontend-build
```

## Next steps

You ran the whole loop: a candidate arrived with a receipt, a person confirmed
it, a search looked only at an official source, and a person's judgment either
added evidence to the trail or left a gap.

- To learn the review screens, shortcuts, and bulk actions, read [[Reviewing]].
- To change the code and run the tests, read [[Contributing]].
- To update the public demo, read [[Deployment]].
