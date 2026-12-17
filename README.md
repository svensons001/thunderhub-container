# ThunderHub container base

A minimal Docker Compose starter for the upstream ThunderHub Lightning node manager.

This is a deployment template, not a copy or fork of ThunderHub's application source. It intentionally contains no production passwords, macaroon files, LND wallet or channel data, ThunderHub database, private host paths, or account-specific node settings.

## Upstream

- Application source: [apotdevin/thunderhub](https://github.com/apotdevin/thunderhub)
- Container image: [apotdevin/thunderhub](https://hub.docker.com/r/apotdevin/thunderhub)
- ThunderHub upstream is MIT-licensed; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- This repository's deployment template is licensed to Sven Hotzkow under the PolyForm Noncommercial License 1.0.0; see [LICENSE](LICENSE).

## Start

1. Copy `.env.example` to `.env`.
2. Replace `DB_ENCRYPTION_KEY` with a unique value. Generate one locally with `openssl rand -hex 32`; keep it in `.env` and do not commit it.
3. Put the LND TLS certificate at `lnd-certs/tls.cert`. Do not put a macaroon, wallet seed, or private key in this repository.
4. Ensure the external Docker network named in `LIGHTNING_DOCKER_NETWORK` exists and that the intended LND container is attached to it.
5. Start ThunderHub with `docker compose up -d`.

The UI listens on port 3000 inside the container. By default, the host binding is loopback-only. Set `THUNDERHUB_BIND` in the untracked `.env` file to an appropriate local address if LAN access is intended; do not expose it directly to the public internet.

## Local persistence

- `data/` holds ThunderHub's SQLite database, which can contain locally configured node connections and encrypted application settings. It is ignored by Git.
- `lnd-certs/` is for the local TLS certificate only and is ignored except for its placeholder file.
- Lightning wallet and channel state remain with the separately operated LND node; they are not included here.

## Configuration

The Compose file uses `DB_TYPE=sqlite`, stores the database at `/data/thunderhub.db`, and points Node.js to the mounted LND certificate at `/lnd/tls.cert`. The external network name and host binding are local settings in `.env`.

See the [ThunderHub upstream documentation](https://docs.thunderhub.io/) for application-specific node connection setup.
