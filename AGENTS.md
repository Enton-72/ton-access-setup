# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

This is **ton-access-setup**, an infrastructure/deployment repo for TON Access — a decentralized RPC gateway node for the TON blockchain. It consists entirely of shell scripts, Docker Compose configuration, NGINX config, and environment files. There is no application-level code (no JS/TS/Python project), no package manager, and no automated test framework.

### Repository structure

- `install.sh` / `baseInstall.sh` — Main installation scripts (run on the target host, require `sudo`, `mytonctrl`, Fastly keys, etc.)
- `functions/` — Bash helper functions sourced by the install scripts
- `ton-access/` — Docker Compose stack: `docker-compose.yaml`, `nginx.conf`, env files (`.env`, `v2.env`, `fastly.env`), `redis/data/`
- `ton-access/config/` — TON blockchain config JSON files (generated at install time; not committed)
- `.github/workflows/main.yml` — CI: runs `install.sh` on a self-hosted `access` runner

### Linting

Run `shellcheck` on all shell scripts:

```bash
shellcheck install.sh baseInstall.sh functions/*
```

Run bash syntax checks:

```bash
for f in install.sh baseInstall.sh functions/*; do bash -n "$f"; done
```

### Docker Compose validation

Validate the compose file without pulling images:

```bash
cd ton-access && docker compose config --quiet
```

### Running the full stack

The Docker Compose stack requires:
1. **Docker & Docker Compose** installed on the host
2. **mytonctrl** installed — generates `/usr/bin/ton/local.config.json` (liteserver config for mainnet)
3. **TON global config files** in `ton-access/config/` — `global-mainnet.json` and `global-testnet.json` (downloaded from `ton-blockchain.github.io` during install)
4. **Fastly CDN keys** in `ton-access/fastly.env` (`FASTLY_SERVICE_ID` and `FASTLY_API_KEY`)

See `README.md` for the full setup procedure.

### Known issues

- The Docker Hub image tags `toncenter/ton-http-api:mainnet` and `toncenter/ton-http-api:testnet` referenced in `docker-compose.yaml` no longer exist. The image now publishes versioned tags (e.g. `v2.0.65`, `latest`). To run locally, pull `toncenter/ton-http-api:latest` and tag it as both `:mainnet` and `:testnet`.
- The `nginx -t` config test will fail outside Docker because upstream hostnames (e.g. `v2-mainnet`) are Docker Compose service names that only resolve within the Docker network. This is expected.
- Cloud Agent VMs may block Docker Hub image pulls due to egress network restrictions. If pulls fail with "connection reset by peer", this is an environment limitation, not a codebase bug.
