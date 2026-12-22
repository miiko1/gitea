# gitea

[Gitea](https://gitea.com) — the homelab's self-hosted Git service at
**gitea.miikonet.net** (Caddy → `192.168.1.50:16501`), with Postgres. This is the instance that
hosts the `miko` and `miikonet` accounts and all homelab stack repos. Deployed as a Dockhand git
stack.

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `server` | `docker.gitea.com/gitea:latest` | runs as uid/gid 1000 |
| `db` | `postgres:19` | upgraded from Postgres 18 on 2026-12-20 (dump/restore — see Operations) |

## Architecture

```
Caddy (gitea.miikonet.net) ──> 192.168.1.50:16501 ──> server:3000 ──> db:5432 (postgres:19)
git over SSH: 192.168.1.50:222 ──> server:22
```

- `server` talks to `db` over the private `gitea` bridge network (compose-created,
  `external: false`); Gitea's DB connection is injected via `GITEA__database__*` env vars.
- Repo/config state lives in the named volume `gitea` (`/data`); Postgres data is a **bind
  mount** `./postgres` in the stack dir on the host.

### Ports

- `16501:3000` — web UI / API (public via `gitea.miikonet.net`)
- `222:22` — git over SSH

### Volumes

| Volume/Bind | Mount | Notes |
| --- | --- | --- |
| `gitea` (named) | `/data` | repos, LFS, avatars, Gitea config |
| `./postgres` (bind) | `/var/lib/postgresql` | Postgres data kept in the stack dir on the host |
| `/etc/timezone`, `/etc/localtime` (binds, ro) | same | host time in the container |

### Environment

`./.env` kept on the host (not committed — see `.env.example`):

- `POSTGRES_USER`, `POSTGRES_PASSWORD` — shared by `server` (GITEA__database__*) and `db`

Gitea DB settings are set via `GITEA__database__*` env vars in the compose file (postgres,
`db:5432`, db name `gitea`).

## Prerequisites

- Docker Engine + Compose v2 on the host.
- ~2 GB RAM for Gitea + Postgres; disk for repos (named volume `gitea`).
- A reverse proxy (Caddy here) terminating TLS for `gitea.<your-domain>`; Gitea itself serves
  plain HTTP on 3000.
- Optional: SSH git on port 222 — point a DNS name at the host and forward/publish 222.

## Setup from scratch

### 1. Directory layout

```
gitea/
├── compose.yaml      # the stack (committed)
├── .env              # POSTGRES_USER / POSTGRES_PASSWORD — not committed
├── .env.example
└── postgres/         # created by the db container on first start (bind mount)
```

### 2. Configure `.env`

```bash
cp .env.example .env
```

| Variable | Purpose | Example | Generate with |
| --- | --- | --- | --- |
| `POSTGRES_USER` | Postgres user for Gitea (created on first init) | `gitea` | — |
| `POSTGRES_PASSWORD` | Postgres password | `change-me-...` | `openssl rand -hex 24` |

Note: these apply only on **first** Postgres init (empty `./postgres`); afterwards the values are
baked into the data dir — changing them requires `ALTER ROLE`/`ALTER USER` inside the container.

### 3. compose.yaml

```yaml
networks:
  gitea:
    external: false

services:
  server:
    image: docker.gitea.com/gitea:latest
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA__database__DB_TYPE=postgres
      - GITEA__database__HOST=db:5432
      - GITEA__database__NAME=gitea
      - GITEA__database__USER=$POSTGRES_USER
      - GITEA__database__PASSWD=$POSTGRES_PASSWORD
    restart: always
    networks:
      - gitea
    volumes:
      - gitea:/data
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "16501:3000"
      - "222:22"
    depends_on:
      - db

  db:
    image: docker.io/library/postgres:19
    restart: always
    environment:
      - POSTGRES_USER=$POSTGRES_USER
      - POSTGRES_PASSWORD=$POSTGRES_PASSWORD
      - POSTGRES_DB=gitea
    networks:
      - gitea
    volumes:
      - ./postgres:/var/lib/postgresql

volumes:
  gitea:
    driver: local
```

### 4. Validate and start

```bash
docker compose config
docker compose up -d
docker compose logs -f server   # first boot runs Gitea install checks; then healthy
```

The installer at `http://<host>:16501/` is pre-seeded by the `GITEA__database__*` env vars — you
only create the first admin account (it becomes site admin).

## Usage

- **Web UI**: `https://gitea.miikonet.net` — repos, orgs (`miikonet`), users (`miko`), Actions,
  Packages.
- **API**: REST at `/api/v1/...`, header `Authorization: token <tok>`. Create tokens under
  Settings → Applications. This workspace's admin token lives at `~/.config/gitea/token`
  (chmod 600, outside any repo). Examples:

```bash
TOK=$(cat ~/.config/gitea/token)
BASE=https://gitea.miikonet.net/api/v1
# who am I
curl -s -H "Authorization: token $TOK" "$BASE/user"
# list repos
curl -s -H "Authorization: token $TOK" "$BASE/repos/search?limit=50"
# read a file (the /readme endpoint 404s; use /raw)
curl -s -H "Authorization: token $TOK" "$BASE/repos/miikonet/kavita/raw/branch/main/README.md"
```

- **Git over HTTPS** (no credential helper configured):

```bash
git -c credential.helper='!f() { echo username=miko; echo password=$(cat ~/.config/gitea/token); }; f' \
  clone https://gitea.miikonet.net/miikonet/<repo>.git
# push the same way:
git -c credential.helper='!f() { echo username=miko; echo password=$(cat ~/.config/gitea/token); }; f' push
```

- **Git over SSH**: port 222 — `git clone ssh://git@gitea.miikonet.net:222/miikonet/<repo>.git`
  (add your SSH key under Settings → SSH Keys).
- **Day-2 ops**:

```bash
docker compose stop && docker compose start
docker compose pull && docker compose up -d   # upgrade Gitea; db stays put
docker compose logs -f server
```

## Healthchecks & troubleshooting

- The committed compose has **no healthchecks** — `docker compose ps` showing `Up` is all you get.
  If you fork this stack, add probes and json-file log rotation. Gitea's verified health endpoint
  is `GET /api/healthz` (200 with `{"status":"pass", "checks":{...}}` including a database ping;
  the bare `/healthz` path 404s on this instance):

```bash
curl -fsS http://127.0.0.1:16501/api/healthz   # from the Docker host
# Postgres probe, if you add one: pg_isready -U "$POSTGRES_USER"
```
- **Server won't start / DB errors**: check `docker compose logs db` — usually a password mismatch
  between `.env` and the already-initialized `./postgres` (creds are fixed at first init).
- **Can't reach the site**: Caddy fronts `gitea.miikonet.net`; during Caddy downtime use
  `http://192.168.1.50:16501` directly.
- **Git push auth fails**: HTTPS push needs username + token (password auth is disabled by
  default on modern Gitea); use the credential-helper pattern above.
- **SSH git fails on 222**: confirm the port is published and your key is registered; the
  container's sshd runs on 22 inside, mapped to 222 on the host.

## Operations

- **PG 18 → 19 upgrade (2026-12-20)**: the PG19 image refuses to start beside existing
  versioned data dirs, so the upgrade was a dump/restore (`pg_dump -Fc`, fresh `initdb`, move the
  old data dir out of the bind mount). Backups: `192.168.1.50:/home/<user>/backups/gitea-pg19-20261220`
  (`gitea.dump`, `postgres-18-data.tar.gz`, `postgres-18-dir`).
- **Backup**: snapshot the `gitea` named volume (repos + config) and `pg_dump` the database; do
  both before upgrades:

```bash
docker compose exec -T db pg_dump -U "$POSTGRES_USER" gitea > gitea-$(date +%F).dump
docker run --rm -v gitea_gitea:/data -v $PWD:/backup alpine tar czf /backup/gitea-data.tgz -C /data .
```

- **Restore**: `pg_restore` the dump into a fresh `db` data dir; untar the volume backup into a
  fresh `gitea` volume; start.
- **Caddy dependency**: Gitea serves `gitea.miikonet.net` through the Caddy stack — during Caddy
  downtime use `http://192.168.1.50:16501` directly.
- **Deploy here**: Dockhand git stack; creds come from the host `.env` (not committed).