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

## Ports

- `16501:3000` — web UI / API (public via `gitea.miikonet.net`)
- `222:22` — git over SSH

## Volumes

| Volume/Bind | Mount | Notes |
| --- | --- | --- |
| `gitea` (named) | `/data` | repos, LFS, avatars, Gitea config |
| `./postgres` (bind) | `/var/lib/postgresql` | Postgres data kept in the stack dir on the host |

## Environment

`./.env` kept on the host (not committed):

- `POSTGRES_USER`, `POSTGRES_PASSWORD` — shared by `server` (GITEA__database__*) and `db`

Gitea DB settings are set via `GITEA__database__*` env vars in the compose file (postgres,
`db:5432`, db name `gitea`).

## API & auth

- REST API: `https://gitea.miikonet.net/api/v1/...` with header `Authorization: token <tok>`.
  Create tokens under Settings → Applications.
- This workspace's admin token lives at `~/.config/gitea/token` (chmod 600, outside any repo).
- Git push without a credential helper:

```bash
git -c credential.helper='!f() { echo username=miko; echo password=$(cat ~/.config/gitea/token); }; f' push
```

## Deploy

```bash
docker compose up -d
```

Or via Dockhand as a git stack. Postgres creds come from the host `.env`.

## Operations

- **PG 18 → 19 upgrade (2026-12-20)**: the PG19 image refuses to start beside existing
  versioned data dirs, so the upgrade was a dump/restore (`pg_dump -Fc`, fresh `initdb`, move the
  old data dir out of the bind mount). Backups: `192.168.1.50:/home/<user>/backups/gitea-pg19-20261220`
  (`gitea.dump`, `postgres-18-data.tar.gz`, `postgres-18-dir`).
- **Backup**: snapshot the `gitea` named volume (repos + config) and `pg_dump` the database; do
  both before upgrades.
- **Caddy dependency**: Gitea serves `gitea.miikonet.net` through the Caddy stack — during Caddy
  downtime use `http://192.168.1.50:16501` directly.
- **SSH git**: clone/push over SSH on port 222 (`ssh://git@gitea.miikonet.net:222/...`).