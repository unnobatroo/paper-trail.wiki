The production stack runs on one Linux server with one NVIDIA GPU. It was
sized for an 8 GB laptop GPU (RTX 4060), 16 GB RAM and a 39 GB root
partition, and everything below fits that. Files: `deploy/zakazserver/`
(Compose, Caddy, SearXNG, database init, backup and phase scripts) and
`deploy/docker/` (API/worker and web images).

```mermaid
flowchart LR
    I((Internet)) -- "80/443 tcp, 443 udp" --> C[Caddy]
    C --> W[web] & A[api]
    A & K[worker] --> D[(db: postgres 16 + pgvector)]
    K --> S[searxng]
    K -- "https, key, CA-pinned" --> G[Goethe on the host]
    B[backup] --> D
```

Only Caddy publishes ports. API, database, search and models stay on the
Compose network or the Docker bridge.

## 1. Host preparation

- Docker with Compose v2 and the NVIDIA Container Toolkit
  (`docker run --rm --gpus all ubuntu nvidia-smi` must show the GPU).
- NVIDIA driver 580 or newer for Goethe.
- Install Goethe and its models: see [[Models]], including the two host
  workarounds and the gateway/firewall setup.

## 2. Configuration

```sh
cd deploy/zakazserver
cp .env.example .env && chmod 600 .env
```

Fill in separate random secrets (`openssl rand -hex 32`; hex avoids URL
quoting), `ACME_EMAIL`, `PAPER_TRAIL_DOMAIN`, an absolute
`PAPER_TRAIL_BACKUP_DIR`, `GOETHE_API_KEY` and `GOETHE_CERT`. The example
pins the HuSpaCy model to an immutable Hugging Face revision with its
SHA256; Docker verifies the hash during the build. Never commit `.env`.

## 3. Database and first start

```sh
docker compose config --quiet
docker compose build
docker compose up -d db
docker compose --profile tools run --rm migrate          # alembic upgrade head
docker compose up -d api frontend searxng backup worker caddy
```

The database init script creates separate `paper_trail_api` and
`paper_trail_worker` logins on a new volume; the migrations grant their
capabilities ([[Database]]). The worker never receives the review key or
the owner credentials. Changing `.env` later does not rotate existing
database passwords.

Then seed the deployment data, which lives in the database, never in the
repository:

```sh
# official sources; --jurisdiction for an asset owner's own sites
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance \
  source add https://jozsefvaros.hu/ --publisher "Józsefvárosi Önkormányzat"
# district streets, squares and parks from OpenStreetMap
docker compose --profile tools run --rm migrate python scripts/ops/seed_gazetteer.py "VIII. kerület"
```

To move existing data in, see the import section of [[Database]].

## 4. GPU phases

Goethe's memory planner keeps 1.8 GB overhead per model plus a 1.5 GB
margin, so on 8 GB the extraction LLM cannot sit next to the retrieval
models. Switch on the host:

```sh
deploy/zakazserver/goethe-phase.sh retrieval    # embeddings + reranker (~3.5 GB), for evidence search
deploy/zakazserver/goethe-phase.sh extraction   # 4B LLM (~5 GB), for ingest
deploy/zakazserver/goethe-phase.sh status
```

Stop the worker before switching (`docker compose stop worker`), start it
after. A job of the wrong kind for the loaded phase fails and the queue
retries it with backoff. Retrieval is the resting phase. Docling parses
on CPU by default; `worker-gpu.yml` enables GPU parsing, only with
nothing loaded in Goethe.

## 5. Edge: DNS, ports, TLS

- Point an A (and optionally AAAA) record for `PAPER_TRAIL_DOMAIN` at the
  server's public address.
- Forward TCP 80, TCP 443 and UDP 443 (HTTP/3) on the router to the
  server.
- Caddy obtains certificates automatically, adds security headers,
  rate-limits the API (custom build with the pinned rate-limit module) and
  redacts `X-Review-Key` from access logs. `/api` keeps its prefix;
  `/healthz` and `/readyz` go to FastAPI.
- Check Docker's own firewall chains as well as UFW; only Caddy may be
  reachable from outside.

```sh
docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile
```

## 6. Backups and restore

The `backup` service writes a daily timestamped directory: a PostgreSQL
custom dump, the roles, a documents archive and SHA256 checksums, with
seven-day retention. Incomplete runs stay `.pending-*`. Role dumps
contain password hashes: restrict the backup directory and encrypt
off-host copies. A same-disk backup is not disaster recovery; copy
completed snapshots off the host daily.

```sh
docker compose stop worker          # consistent snapshot for a migration
docker compose run --rm backup once
deploy/zakazserver/restore-check.sh /srv/paper-trail/backups/<stamp>
docker compose up -d worker
```

`restore-check.sh` verifies the checksums and archive, restores into a
disposable network-isolated PostgreSQL container, queries counts and
removes the container and its volume. It never touches the live database.

## 7. Operations

All maintenance runs through the `migrate` service, which has the owner
credentials:

```sh
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance reset          # dry run
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance reset --yes
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance rerun
docker compose --profile tools run --rm migrate python -m paper_trail.maintenance source list
```

See [[Reviewing]] for what `reset` keeps. Health: `GET /healthz`
(liveness) and `GET /readyz`, which performs a database write in a
rolled-back transaction.

## Acceptance before going public

Offline checks green, the Postgres integration check green, the model
evaluation run, a real restore done, review-key rejection verified,
internal ports unreachable from outside, and TLS working. Keep the last
dumps and source files for rollback.
