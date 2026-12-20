# gitea

[Gitea](https://gitea.com) — this instance's source. Dockhand git stack.

- Ports: 16501 → 3000 (web), 222 → 22 (git ssh)
- Data: named volume `gitea` → `/data`, bind `./postgres` → `/var/lib/postgresql`
- Env: `./.env` kept on the host (`POSTGRES_USER`, `POSTGRES_PASSWORD`)