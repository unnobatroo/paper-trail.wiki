This guide explains how to run Paper Trail in production on one self-hosted
Linux server with one NVIDIA GPU. It assumes you know Docker Compose and a
shell. Everything it uses is in the repository: `deploy/zakazserver/` holds the
Compose file, Caddy, SearXNG, database setup, and the backup and GPU-phase
scripts, and `deploy/docker/api.Dockerfile` builds both application images.

In the commands, `your-server` is the machine, `paper-trail.example.org` its
public domain, and `<...>` a value you choose.

<!-- prettier-ignore -->
> [!CAUTION]
> Never commit a filled-in `.env`.

## What runs where

The stack is a few containers plus a model server on the host.

```mermaid
flowchart LR
    NET((Internet)) -->|"80, 443 tcp<br/>443 udp"| CADDY
    subgraph compose ["Docker Compose on your-server"]
        CADDY["caddy<br/>TLS, headers, rate limit"] --> API["api<br/>uvicorn, 1 worker:<br/>REST API + app (static)"]
        API --> DB[("db<br/>Postgres 16 + pgvector")]
        WORKER["worker<br/>ingest, evidence, corpus jobs"] --> DB
        WORKER --> SX["searxng<br/>private search"]
        BACKUP["backup<br/>daily dumps"] --> DB
    end
    subgraph host ["On the host"]
        GOETHE["Goethe gateway :8443"]
        GOETHE --- RET["retrieval phase<br/>embeddings + reranker"]
        GOETHE --- EXT["extraction phase<br/>4B LLM"]
    end
    WORKER -->|"https, API key,<br/>pinned certificate"| GOETHE
    WORKER --> WEB["official websites<br/>allowlisted"]
    WORKER --> JEV["TypeSafe API<br/>optional judge"]
```

| Service | Image | Memory cap | Role |
|---|---|---|---|
| `caddy` | Custom Caddy build with the rate-limit module | 192 MB | The only service with published ports |
| `api` | `paper-trail-api:local` | 768 MB | API and app in one uvicorn process |
| `worker` | `paper-trail-worker:local` | 4 GB | Runs jobs; its image adds Docling, huSpaCy, and GLiNER on CPU-only PyTorch |
| `db` | `pgvector/pgvector:pg16` | 2 GB | The only data store |
| `searxng` | SearXNG, pinned by digest | 256 MB | `site:` searches without a third-party API key |
| `backup` | `pgvector/pgvector:pg16` | 256 MB | Daily dump loop |
| `migrate` | The api image, profile `tools` | | Owner login; runs Alembic and maintenance commands on demand |

These choices are deliberate:

- The API has one uvicorn worker, because slow work runs in the `worker`
  container.
- The `api` image builds the app in a Node stage and serves it from
  `/app/frontend/dist` (`FRONTEND_DIR`).
- The worker has no review rights. It logs in as `paper_trail_worker` with an
  empty `REVIEW_KEY`; see [[Database]].
- Only Caddy is reachable from outside. The API, database, search, and models
  stay on the Compose network or the host.

## Step 1: Prepare the host

The host needs Docker with Compose v2, an NVIDIA driver, and Goethe (step 2).
The containers don't use the GPU directly, so you don't need the NVIDIA
Container Toolkit.

## Step 2: Set up the model server

Every GPU model runs on the host behind
[Goethe](https://github.com/meshapplied/goethe), an OpenAI-compatible gateway.
The containers reach it as `https://goethe:8443/v1` through
`extra_hosts: goethe:host-gateway`. [[Models]] explains the models and phases.

1. Install Goethe from its release installer.
2. Add the registry models, for example
   `goethe install --model Qwen/Qwen3-Embedding-0.6B --yes`. Put models that
   aren't in a registry, such as the bf16 reranker and the project's LLM, in
   `~/.goethe/models/<org>__<name>`, then run `goethe scan --yes`.
3. Create an API key for the app:

   ```sh
   goethe key --create paper-trail --rpm 0 --raw
   ```

4. Restrict the gateway to the containers: bind it to the Docker bridge
   address, allowlist the Docker networks, and let the firewall admit only
   those networks to the gateway port.
5. Check the certificate. The app verifies HTTPS to the model server against
   `GOETHE_CERT`, mounted as `MODEL_CA_BUNDLE` for model calls only. The
   certificate must name the hosts clients use (`goethe` and `localhost`). If
   Goethe's certificate has no subject alternative names, replace
   `~/.goethe/nginx/certs/server.crt` and `server.key` with a self-signed pair
   that does.

## Step 3: Configure

Create the deployment's `.env`:

```sh
cd deploy/zakazserver
cp .env.example .env && chmod 600 .env
```

Then fill it in:

| Variable | Value |
|---|---|
| `DB_PASSWORD` | Owner password (migrations, maintenance, backups) |
| `API_DB_PASSWORD` | Password of `paper_trail_api` |
| `WORKER_DB_PASSWORD` | Password of `paper_trail_worker` |
| `REVIEW_KEY` | The shared review key, at least 32 characters |
| `SEARXNG_SECRET` | SearXNG's secret |
| `ACME_EMAIL` | Email for Let's Encrypt |
| `DOMAIN` | The public domain, such as `paper-trail.example.org` |
| `ALLOWED_DOMAINS` | Usually empty; sources belong in the registry (step 4) |
| `BACKUP_DIR` | Absolute host path for backups, such as `/srv/paper-trail/backups` |
| `HUSPACY_MODEL_URL` | Already set: huSpaCy 3.8.1 pinned to an immutable revision and SHA-256, checked at build time |
| `GOETHE_API_KEY` | The key from step 2 |
| `GOETHE_CERT` | Absolute path of Goethe's certificate on the host |
| `TYPESAFE_API_KEY` | Optional. Turns on the judge in the worker; see [[Models]] |

Generate each secret separately, for example with `openssl rand -hex 32` (hex
avoids URL quoting). The app's other settings are fixed in
`docker-compose.yml`; [[Reference]] lists them.

<!-- prettier-ignore -->
> [!WARNING]
> The database passwords are read only when the database volume is first
> created; changing `.env` later doesn't change them. To rotate one, run
> `docker compose exec db psql -U paper_trail -c "ALTER ROLE paper_trail_api PASSWORD '...'"`
> (and the same for `paper_trail_worker`), then update `.env`.

## Step 4: Start the stack

Build and start the services in order:

```sh
docker compose config --quiet                       # the file and .env are valid
docker compose build
docker compose up -d db                             # first start creates the api and worker logins
docker compose --profile tools run --rm migrate     # alembic upgrade head, as the owner
docker compose up -d api searxng backup worker caddy
```

The stack doesn't know your municipality yet. That knowledge is data in the
database, loaded through `migrate`, the service with the owner login.

1. Load the language profile. The image doesn't include the test fixtures, so
   mount the file:

   ```sh
   docker compose --profile tools run --rm \
     -v "$(pwd)/../../tests/fixtures/profiles:/profiles:ro" \
     migrate python -m paper_trail.maintenance profile import /profiles/hu.json
   ```

2. Fill the source registry. The municipality's own sites are searched for
   every commitment; add `--jurisdiction` for an asset owner's sites (see
   [[Accountability-Rules]]):

   ```sh
   docker compose --profile tools run --rm migrate python -m paper_trail.maintenance \
     source add https://jozsefvaros.hu/ --publisher "Józsefvárosi Önkormányzat"
   docker compose --profile tools run --rm migrate python -m paper_trail.maintenance \
     source add https://www.vizmuvek.hu/hu/beruhazasok --publisher "Fővárosi Vízművek" \
     --jurisdiction public_utility_water
   ```

3. Seed the gazetteer from OpenStreetMap (needs internet access):

   ```sh
   docker compose --profile tools run --rm migrate python scripts/ops/seed_gazetteer.py "VIII. kerület" --admin-level 9
   ```

4. Optional: build the corpus of each official site. Listing takes about a
   minute; reading runs as background batches of the newest documents first:

   ```sh
   docker compose --profile tools run --rm migrate python -m paper_trail.maintenance corpus list jozsefvaros.hu
   docker compose --profile tools run --rm migrate python -m paper_trail.maintenance corpus build jozsefvaros.hu --batches 20 --size 50
   docker compose --profile tools run --rm migrate python -m paper_trail.maintenance corpus status
   ```

   Reading runs at about 18 documents a minute. It needs the retrieval phase.

5. Copy the strategy PDFs to the `documents` volume, which **Ingest** lists:

   ```sh
   docker compose exec api mkdir -p /app/data/source_documents
   docker compose cp strategy.pdf api:/app/data/source_documents/
   ```

Open `https://paper-trail.example.org`, enter the review key in **Settings**,
and ingest your first strategy; see [[Reviewing]].

## Step 5: Switch GPU phases

On an 8 GB GPU, the LLM doesn't fit beside the retrieval models, so the GPU
runs one phase at a time:

```sh
deploy/zakazserver/goethe-phase.sh extraction   # the LLM (about 5 GB): ingest and notes
deploy/zakazserver/goethe-phase.sh retrieval    # embeddings + reranker (about 3.5 GB): searches, corpus
deploy/zakazserver/goethe-phase.sh status
```

Stop the worker before you switch, so no job loses its model halfway:

```sh
docker compose stop worker
deploy/zakazserver/goethe-phase.sh extraction
docker compose start worker
# ... ingest, wait for it to finish ...
docker compose stop worker
deploy/zakazserver/goethe-phase.sh retrieval
docker compose start worker
```

Retrieval is the resting phase, because evidence searches are the everyday
work. A job that needs a model that isn't loaded fails with the model server's
error; switch phases and rerun it. `EMBED_ID`, `RERANK_ID`, and `LLM_ID`
override the model IDs each phase loads. Docling runs on the worker's CPU and
isn't part of either phase.

## Step 6: Set up DNS, ports, and TLS

To serve a real domain:

1. Point an A record (and optionally an AAAA record) at the server's public
   address.
2. Forward TCP 80, TCP 443, and UDP 443 (HTTP/3) to the server.
3. Check Docker's firewall chains as well as the host firewall; only Caddy
   must be reachable.

Caddy (`caddy/Caddyfile`) handles the rest:

- It obtains and renews certificates and serves HTTP/1.1, HTTP/2, and HTTP/3.
- It adds security headers (HSTS, `nosniff`, `DENY` framing, a strict referrer
  policy) and hides its `Server` header.
- For `/api/*`, `/healthz`, and `/readyz`, it caps request bodies at 25 MB and
  limits each client address to 120 requests a minute.
- It removes the `X-Review-Key` header from its access logs.

After you change the Caddyfile, validate it:

```sh
docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile
```

### Without port forwarding: Cloudflare Tunnel

If your domain's DNS is on Cloudflare but you can't open ports, a
[Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
serves the app through an outgoing connection. `expose.yml` publishes the app
on the server's localhost only, so the tunnel is the one way in, and Caddy
stays off.

1. Create the tunnel:

   ```sh
   cloudflared tunnel login                         # pick your domain in the browser
   cloudflared tunnel create paper-trail            # writes ~/.cloudflared/<id>.json
   cloudflared tunnel route dns paper-trail paper-trail.example.org
   ```

2. Copy the credentials file to `/etc/cloudflared/` and write
   `/etc/cloudflared/config.yml`:

   ```yaml
   tunnel: <id>
   credentials-file: /etc/cloudflared/<id>.json
   ingress:
     - hostname: paper-trail.example.org
       service: http://localhost:8000
     - service: http_status:404
   ```

3. Install it as a service:

   ```sh
   sudo cloudflared service install
   sudo systemctl restart cloudflared
   ```

### Without a domain: Tailscale Funnel

[Tailscale Funnel](https://tailscale.com/kb/1223/funnel) serves the app at
`https://<machine>.<tailnet>.ts.net` without a domain:

```sh
cd deploy/zakazserver
export COMPOSE_FILE=docker-compose.yml:expose.yml   # keep this for every compose command
docker compose up -d api worker searxng backup       # caddy stays off
sudo tailscale funnel --bg 8000                      # the first run prints a link to enable Funnel
sudo tailscale funnel --bg 8000 off                  # take it offline
```

`tailscale funnel status` shows whether it's on and which address it serves.

<!-- prettier-ignore -->
> [!WARNING]
> Both routes skip Caddy: no extra security headers and no `/api` rate limit.
> Writes still need the review key. Once you have a domain and open ports,
> remove `expose.yml` from `COMPOSE_FILE` and start `caddy`.

## Step 7: Back up and restore

The `backup` service writes one dated folder a day into `BACKUP_DIR`: a
PostgreSQL custom-format dump, the roles (`pg_dumpall --globals-only`), an
archive of the documents volume, and SHA-256 checksums. It keeps seven days. A
run in progress is named `.pending-<stamp>` until it finishes.

<!-- prettier-ignore -->
> [!WARNING]
> The role dump contains password hashes. Restrict the backup folder and
> encrypt any copy that leaves the host. A backup on the same disk isn't
> disaster recovery, so copy finished snapshots off the host daily.

Before anything risky, such as a migration, take a snapshot and prove it
restores:

```sh
docker compose stop worker
docker compose run --rm backup once
deploy/zakazserver/restore-check.sh /srv/paper-trail/backups/<stamp>
docker compose start worker
```

`restore-check.sh` verifies the checksums and the archive, restores into a
disposable Postgres container with no network, counts commitments and links,
and removes the container. It never touches the live database.

## Step 8: Operate it

All maintenance runs through `migrate`:

```sh
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance reset          # dry run
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance reset --yes    # erase machine output
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance rerun          # queue every evidence search
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance source list
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance notes generate # needs the extraction phase
```

[[Reviewing]] explains what `reset` keeps; [[Reference]] lists every command.

To upgrade, stop the worker, back up, migrate, and start everything again:

```sh
git pull
docker compose build
docker compose stop worker
docker compose run --rm backup once
docker compose --profile tools run --rm migrate
docker compose up -d
```

<!-- prettier-ignore -->
> [!IMPORTANT]
> Migration `0014_stemmed_lexical` empties the `chunks` cache. The first
> searches after that upgrade embed their pages again, and any corpus items
> already marked `indexed` must be reset to `listed` and built again.

For health checks, `GET /healthz` answers while the process runs, and
`GET /readyz` writes to the database in a rolled-back transaction and answers
`503` if it can't. The `api` container's health check uses `/readyz`, and
Caddy waits for it.

Reviewers' review key, language, and color scheme live in their browsers, not
on the server. When you rotate `REVIEW_KEY`, each reviewer enters the new key
once in **Settings**.

## Before going public

Check each item before you share the URL:

- [ ] `make check` passes, and so does `scripts/ops/check_postgres.py` against a
  disposable database; see [[Database]].
- [ ] The extraction evaluation has run for the model you deploy; see
  [[Models]].
- [ ] A real restore succeeded with `restore-check.sh`.
- [ ] A change without the review key is refused.
- [ ] The database, the API port, SearXNG, and Goethe are unreachable from
  outside.
- [ ] TLS works on the public domain.

## The public demo

A read-only copy of the Józsefváros data runs at
<https://paper-trail-demo.vercel.app>, separate from the production stack and
built for a free tier:

- The built app is served as static files from Vercel's CDN (`vercel.json`).
- The same FastAPI app runs as one Vercel serverless function (`api/index.py`),
  so only `/api/*` reaches Python.
- `scripts/ops/export_demo_sql.py` copies the reviewed tables into a separate
  `demo` schema in a hosted Postgres. It rewrites only the `INSERT` and `setval`
  statements, so quoted source text stays verbatim.
- Three things keep it read-only: a `REVIEW_KEY` on the function, a database
  login that can only `SELECT` from `demo` in read-only transactions, and no
  write grants.
- `API_CACHE_SECONDS` lets the CDN cache `GET /api` responses;
  `DB_TRANSACTION_POOLER=1`, `DB_POOL_SIZE`, and `DB_MAX_OVERFLOW` suit a
  serverless pooler; see [[Reference]].

To refresh the data, run the export again, recreate the `demo` schema, and
grant `SELECT` again. To redeploy the app, run `vercel deploy --prod` from a
checkout of the demo branch. The secrets live in Vercel's environment
variables, never in the repository.

## Next steps

For every setting the Compose file sets, see [[Reference]]. For the models and
phases, see [[Models]].
