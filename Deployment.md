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
   tables in the `demo` schema first. Copy the tables before you do.
2. If the language profile changed, update its row in `demo.language_profiles`.
3. From a clean checkout of `main`, run `npx vercel deploy --prod`.
4. Check that `/api/meta`, `/api/workspace`, and the overview load.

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

## Next steps

To see what each model does, read [[Models]].
