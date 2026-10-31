This is the how-to guide for running Paper Trail in production on one self-hosted Linux server with one NVIDIA GPU. It's for operators comfortable with Docker Compose and a shell. Everything here is in the repository under `deploy/zakazserver/` (Compose file, Caddy, SearXNG, database init, backup and GPU-phase scripts) and `deploy/docker/` (the application image).

**What you'll learn:** what runs where, how to configure and start the stack, how to load the deployment's data, how to switch the GPU between its two jobs, and how to back up, restore and maintain it.

> [!NOTE]
> Placeholders: `your-server` is the machine, `paper-trail.example.org` its public domain, `<...>` a value you choose. Never commit a filled-in `.env`.

## What runs where

```mermaid
flowchart LR
    NET((Internet)) -->|"80, 443 tcp<br/>443 udp"| CADDY
    subgraph compose ["Docker Compose on your-server"]
        CADDY["caddy<br/>TLS, headers, rate limit"] --> API["api<br/>uvicorn, 1 worker:<br/>REST API + NiceGUI workspace"]
        API --> DB[("db<br/>Postgres 16 + pgvector")]
        WORKER["worker<br/>ingest + evidence jobs"] --> DB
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
```

| Service | Image | Memory cap | Role |
|---|---|---|---|
| `caddy` | custom Caddy build with the rate-limit module | 192 MB | the only service with published ports |
| `api` | `paper-trail-api:local` | 768 MB | API and workspace in one uvicorn process |
| `worker` | `paper-trail-worker:local` | 4 GB | runs jobs; image adds Docling, huSpaCy and GLiNER |
| `db` | `pgvector/pgvector:pg16` | 2 GB | the only data store |
| `searxng` | SearXNG, pinned by digest | 256 MB | `site:` searches, no third-party API key |
| `backup` | `pgvector/pgvector:pg16` | 256 MB | daily dump loop |
| `migrate` | the api image, profile `tools` | | owner login, runs Alembic and maintenance commands on demand |

Why it's shaped like this:

- **One uvicorn worker.** The NiceGUI workspace keeps each browser tab's state in the process, over a websocket. Several processes would split that state. Slow work already runs in the `worker` container, so one API process is enough.
- **The worker has no review powers.** It logs in as `paper_trail_worker` and gets an empty `REVIEW_KEY` ([[Database]]).
- **Only Caddy is reachable.** The API, the database, search and the models stay on the Compose network or the host.

## 1. Prepare the host

- Docker with Compose v2.
- An NVIDIA driver and Goethe installed on the host (next step).
- Only if you want GPU PDF parsing (`worker-gpu.yml`): the NVIDIA Container Toolkit, so `docker run --rm --gpus all ubuntu nvidia-smi` shows the GPU.

## 2. Set up the model server (Goethe)

Every GPU model runs on the host behind [Goethe](https://github.com/meshapplied/goethe), an OpenAI-compatible gateway. [[Models]] explains the models and why there are phases. The containers reach the host as `goethe` (`extra_hosts: goethe:host-gateway`) at `https://goethe:8443/v1`.

1. **Install** Goethe from its release installer, then install the models: `goethe install --model Qwen/Qwen3-Embedding-0.6B --yes`. A model folder placed in `~/.goethe/models/<org>__<name>` is registered with `goethe scan --yes`; that's how the bf16 reranker and the project's own LLM are added.
2. **Create an API key** for the application:
   ```sh
   goethe key --create paper-trail --rpm 0 --raw
   ```
3. **Make the gateway reachable from containers but not from your network.** Bind it to the Docker bridge address, allowlist the Docker networks, and let the firewall allow only those networks to reach the gateway port.
4. **Give it a usable certificate.** The application verifies HTTPS to the model server using the certificate in `GOETHE_CERT` (mounted into the containers as `MODEL_CA_BUNDLE`, which applies to model calls only). The certificate must name the hosts clients use (`goethe`, `localhost`); if Goethe's generated one has no subject alternative names, replace `~/.goethe/nginx/certs/server.crt` and `server.key` with a self-signed pair that does.

## 3. Configure

```sh
cd deploy/zakazserver
cp .env.example .env && chmod 600 .env
```

| Variable | What to put |
|---|---|
| `DB_PASSWORD` | owner password (migrations, maintenance, backups) |
| `API_DB_PASSWORD` | password of `paper_trail_api` |
| `WORKER_DB_PASSWORD` | password of `paper_trail_worker` |
| `REVIEW_KEY` | the shared review key, at least 32 characters (production refuses less) |
| `SEARXNG_SECRET` | SearXNG's secret |
| `ACME_EMAIL` | email for Let's Encrypt |
| `DOMAIN` | the public domain, e.g. `paper-trail.example.org` |
| `ALLOWED_DOMAINS` | normally empty; sources belong in the registry (below) |
| `BACKUP_DIR` | absolute host path for backups, e.g. `/srv/paper-trail/backups` |
| `HUSPACY_MODEL_URL` | already set: huSpaCy 3.8.1 pinned to an immutable Hugging Face revision and SHA-256, checked during the build |
| `GOETHE_API_KEY` | the key from step 2 |
| `GOETHE_CERT` | absolute path of Goethe's certificate on the host |

Generate each secret separately, e.g. `openssl rand -hex 32` (hex avoids URL-quoting problems). The application settings themselves (models, search, parser...) are fixed in `docker-compose.yml`; [[Reference]] lists them all.

> [!WARNING]
> The database passwords are only read when the database volume is first created. Changing `.env` later does **not** change them. To rotate one:
> `docker compose exec db psql -U paper_trail -c "ALTER ROLE paper_trail_api PASSWORD '...'"` (same for `paper_trail_worker`), then update `.env`.

## 4. First start

```sh
docker compose config --quiet                       # the file and .env are valid
docker compose build
docker compose up -d db                             # first start creates the api and worker logins
docker compose --profile tools run --rm migrate     # alembic upgrade head, as the owner
docker compose up -d api searxng backup worker caddy
```

### Load the deployment's data

Deployment data lives in the database, never in the repository. All of these run through `migrate`, which has the owner login.

**The language profile.** The image doesn't contain the test fixtures, so mount the profile file:

```sh
docker compose --profile tools run --rm \
  -v "$(pwd)/../../tests/fixtures/profiles:/profiles:ro" \
  migrate python -m paper_trail.maintenance profile import /profiles/hu.json
```

**The source registry.** The municipality's own sites are searched for every commitment. Add `--jurisdiction` for an asset owner's sites ([[Accountability-Rules]]):

```sh
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance \
  source add https://jozsefvaros.hu/ --publisher "Józsefvárosi Önkormányzat"
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance \
  source add https://www.vizmuvek.hu/hu/beruhazasok --publisher "Fővárosi Vízművek" \
  --jurisdiction public_utility_water
```

**The gazetteer.** Streets, squares and parks from OpenStreetMap (needs internet):

```sh
docker compose --profile tools run --rm migrate python scripts/ops/seed_gazetteer.py "VIII. kerület" --admin-level 9
```

**Strategy PDFs.** The *Ingest* dialog lists files in `/app/data/source_documents/` on the shared `documents` volume:

```sh
docker compose exec api mkdir -p /app/data/source_documents
docker compose cp strategy.pdf api:/app/data/source_documents/
```

Then open `https://paper-trail.example.org`, enter the review key and ingest ([[Reviewing]]).

## 5. Switch GPU phases

On an 8 GB GPU the LLM can't sit next to the retrieval models, so the GPU runs one phase at a time. Switch on the host:

```sh
deploy/zakazserver/goethe-phase.sh extraction   # the LLM (~5 GB): for ingest and notes
deploy/zakazserver/goethe-phase.sh retrieval    # embeddings + reranker (~3.5 GB): for evidence searches
deploy/zakazserver/goethe-phase.sh status
```

A safe switch:

```sh
docker compose stop worker
deploy/zakazserver/goethe-phase.sh extraction
docker compose start worker
# ... ingest, wait for it to finish ...
docker compose stop worker
deploy/zakazserver/goethe-phase.sh retrieval
docker compose start worker
```

Retrieval is the resting phase, since evidence searches are the everyday work. A job that needs a model that isn't loaded fails with the model server's error; start it again after switching. The model ids can be overridden with `EMBED_ID`, `RERANK_ID` and `LLM_ID`.

**GPU PDF parsing.** Docling runs on the CPU by default. `worker-gpu.yml` gives the worker the GPU and sets `PARSER_DEVICE=cuda`. Only use it when Goethe has nothing loaded:

```sh
docker compose -f docker-compose.yml -f worker-gpu.yml up -d worker
```

## 6. The edge: DNS, ports, TLS

- Point an A (and optionally AAAA) record for your domain at the server's public address.
- Forward TCP 80, TCP 443 and UDP 443 (HTTP/3) to the server.
- Check Docker's own firewall chains as well as your host firewall: only Caddy may be reachable from outside.

Caddy (`caddy/Caddyfile`):

- obtains and renews certificates automatically, and serves HTTP/1.1, HTTP/2 and HTTP/3;
- adds security headers (HSTS, `nosniff`, `DENY` framing, a strict referrer policy) and hides its `Server` header;
- for `/api/*`, `/healthz` and `/readyz`: caps request bodies at 25 MB and rate-limits to 120 requests per minute per client address;
- proxies everything else to the workspace, websocket included;
- deletes the `X-Review-Key` header from its access logs.

Validate a changed Caddyfile:

```sh
docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile
```

### No domain yet? Tailscale Funnel

Until DNS and port forwarding are in place, you can put the app online without Caddy. `expose.yml` publishes the app on the server's **localhost only**, and [Tailscale Funnel](https://tailscale.com/kb/1223/funnel) puts HTTPS in front of it with a `https://<machine>.<tailnet>.ts.net` address:

```sh
cd deploy/zakazserver
export COMPOSE_FILE=docker-compose.yml:expose.yml   # keep this for every compose command
docker compose up -d api worker searxng backup       # caddy stays off
sudo tailscale funnel --bg 8000                      # first run prints a link to enable Funnel
sudo tailscale funnel --bg 8000 off                  # take it offline again
```

> [!WARNING]
> This path skips Caddy, so there are no extra security headers and no `/api` rate limit. Writes still need the review key. Switch to Caddy once the domain is ready: drop `expose.yml` from `COMPOSE_FILE` and start the `caddy` service.

## 7. Backups and restore

The `backup` service writes one timestamped directory per day to `BACKUP_DIR`: a PostgreSQL custom-format dump, the roles (`pg_dumpall --globals-only`), an archive of the documents volume, and SHA-256 checksums. It keeps seven days. A run in progress is named `.pending-<stamp>` until it completes.

> [!WARNING]
> The role dump contains password hashes: restrict the backup directory and encrypt copies that leave the host. A backup on the same disk is not disaster recovery; copy completed snapshots off the host daily.

Take a consistent snapshot (for example before a migration) and prove it restores:

```sh
docker compose stop worker
docker compose run --rm backup once
deploy/zakazserver/restore-check.sh /srv/paper-trail/backups/<stamp>
docker compose start worker
```

`restore-check.sh` verifies the checksums and the archive, restores into a throwaway Postgres container with no network, counts commitments and links, and removes the container and its volume. It never touches the live database.

## 8. Day-to-day operations

All maintenance runs through `migrate`:

```sh
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance reset          # dry run
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance reset --yes    # erase machine output
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance rerun          # re-queue every evidence search
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance source list
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance notes generate # needs the extraction phase
```

See [[Reviewing]] for what `reset` keeps, and [[Reference]] for every command.

**Upgrading:**

```sh
git pull
docker compose build
docker compose stop worker
docker compose run --rm backup once
docker compose --profile tools run --rm migrate
docker compose up -d
```

**Health.** `GET /healthz` answers as long as the process runs. `GET /readyz` performs a database write in a rolled-back transaction and answers `503` if it can't; the `api` container's health check uses it, and Caddy waits for it.

**Workspace sessions.** The per-browser storage (saved review key, language choice) lives in `/app/data/.nicegui` on the `documents` volume, so it survives restarts. Its cookie is signed with a secret derived from `REVIEW_KEY`, so after rotating the key every reviewer starts a fresh session and enters the new key once.

## Before going public

- [ ] `make check` green, and `scripts/ops/check_postgres.py` green against a throwaway database ([[Database]])
- [ ] the extraction evaluation run for the model you deploy ([[Models]])
- [ ] a real restore done with `restore-check.sh`
- [ ] a change without the review key is refused
- [ ] the database, API port, SearXNG and Goethe are unreachable from outside
- [ ] TLS works on the public domain

Keep the last dumps and source files for rollback.

## Next

- Every setting the Compose file sets: [[Reference]].
- The models and phases explained: [[Models]].
