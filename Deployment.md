This page covers the public demo, the only place Paper Trail runs today, and
what a server of your own would need. To run it on your computer, follow
[[Getting-Started]] instead.

## The public demo

<https://paper-trail-demo.vercel.app> is a read-only copy of the Józsefváros
data.

- Vercel serves the built app, and runs the API as one function
  (`api/index.py`, `vercel.json`).
- The data is in a hosted Postgres database, in a schema named `demo`.
- Nobody can change it: the database login can only read, and the review key is
  private.
- It has no models and runs no jobs, so you can't ingest or search there.

### Release a new version

Merging to `main` doesn't update the demo. Release it yourself:

1. If the release has a new file in `db/sql/`, make the same change to the
   tables in the `demo` schema first. Copy the tables before you do. Let the
   read-only login read any new table, or the pages that use it fail:
   `source_copies`, for example, is read with every match, and `changes` by the
   history and the feed. Do this before you release the code: the new version
   needs the new tables, and additions like these don't disturb the old one.
2. If the language profile changed, update its row in `demo.language_profiles`.
3. Once, before the first release with the history: set `PUBLIC_URL` to
   `https://paper-trail-demo.vercel.app` in Vercel, so the feed and shared
   previews link there.
4. From a clean checkout of `main`, run `npx vercel deploy --prod`.
5. Check that `/api/meta`, `/api/workspace`, `/api/changes`, and the overview
   load.

The demo doesn't have migrations 026 to 029 yet, so it runs without saved
copies, the history, the check of the city's reports, and the done mark.

To go back, promote the previous deployment in Vercel. Preview deployments have
no database settings, so they prove only that the build works.

<!-- prettier-ignore -->
> [!CAUTION]
> The database holds other data outside `demo`. Never change another schema.

### Replace the demo's data

1. Bring the source database up to date: run the migrations and import the
   language profile, as in [[Getting-Started]].
2. Export it:

   ```sh
   uv run python scripts/ops/export_demo_sql.py "$DATABASE_URL" OUT_DIR --pg-dump "$(which pg_dump)"
   ```

3. Drop the `demo` schema, then apply `demo_schema.sql` and `demo_data.sql`.
4. Give the read-only login access again. The commands are at the top of
   `export_demo_sql.py`.

## A server of your own

There's no ready-made server setup. The code supports one, and it needs:

- PostgreSQL 16 with pgvector, and the three logins in [[Database]].
- The API with `APP_ENV=production`. It then insists on a review key, a
  separate worker, and an embedding server.
- The worker, `python -m paper_trail.worker`, which reads PDFs and runs
  searches.
- Model servers for reading strategies and ranking evidence; see [[Models]].
- HTTPS in front of the API, and backups of the database.

`deploy/docker/api.Dockerfile` builds an image for the API and one for the
worker. [[Reference]] lists every setting.

### Set up the database, the API, and the worker

Start from an empty database.

1. As a database administrator, create the two service logins. Do this before
   the migrations, because they grant rights only to logins that exist. Running
   them again later doesn't add the rights.

   ```sql
   CREATE ROLE paper_trail_api LOGIN PASSWORD '<API_PASSWORD>';
   CREATE ROLE paper_trail_worker LOGIN PASSWORD '<WORKER_PASSWORD>';
   ```

2. Create the tables and load a language profile, as the owner:

   ```sh
   export DATABASE_URL='postgresql://paper_trail:<OWNER_PASSWORD>@<HOST>/paper_trail'
   uv run alembic -c db/alembic.ini upgrade head
   uv run python -m paper_trail.maintenance profile import tests/fixtures/profiles/hu.json
   ```

3. Give the API and the worker these settings. Never give either one the owner
   login.

   | Setting | API | Worker |
   |---|---|---|
   | `APP_ENV` | `production` | `production` |
   | `JOB_MODE` | `external` | `external` |
   | `PROCESS_ROLE` | `api` | `worker` |
   | `DATABASE_URL` | The `paper_trail_api` login | The `paper_trail_worker` login |
   | `REVIEW_KEY` | The output of `openssl rand -hex 32` | Not needed |
   | `PUBLIC_URL` | The site's public address | Not needed |
   | `EMBED_MODEL` | `openai:<MODEL>` | `openai:<MODEL>` |
   | `EMBED_BASE_URL` | Your embedding server | Your embedding server |
   | `DOCUMENT_DIR` | A folder both can read | The same folder |

4. Start the API, then the worker:

   ```sh
   uv run uvicorn paper_trail.api.app:app --host 127.0.0.1 --port 8000
   uv run python -m paper_trail.worker
   ```

To update, run the migrations as the owner before you start the new version.
Confirmed sources get a public copy on the Wayback Machine unless you set
`SAVE_COPIES=false` for the API and the worker; see [[How-It-Works]].

The worker refuses to start with any login other than `paper_trail_worker`. The
database and worker steps were tried on an empty PostgreSQL 16. GitHub
builds the Docker images and loads their code, but they weren't tried running
together, and neither were real model servers.

## Next steps

To see what each model does, read [[Models]].
