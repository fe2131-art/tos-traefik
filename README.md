# Traefik for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Traefik](https://traefik.io/) — a modern HTTP reverse proxy and load
balancer (a cloud-native application proxy) — for TerraMaster NAS
devices running TOS 7.0+.

Traefik routes traffic to services with automatic discovery, a web
dashboard and an API, all in a single container — no external
database is needed. Packaged from the official Traefik Docker image
(MIT license). The dashboard has no authentication by default: it is
intended for LAN use only; do not expose the dashboard port to the
internet.

## Package contents

The submitted package (`traefik-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide, Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `traefik-fe2131art.lang` | Multilingual listing text (26 languages) |
| `traefik-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`traefik:v3.8.0` (multi-architecture: `linux/amd64` + `linux/arm64`),
pinned to a fixed version tag. Traefik is stateless in this package
and stores no data. The web (`:80`) and websecure (`:443`)
entrypoints exist inside the container but are NOT published to the
host, so out of the box Traefik serves the dashboard only and does
not proxy traffic; to proxy traffic, edit the compose file to publish
the entrypoint ports. No routing is configured initially: add routes
by editing the compose file to enable the file provider (with a
mounted config folder) or the Docker provider (with the Docker
socket). The image ships its own ping endpoint (`/ping`, enabled
with `--ping=true`).

Web UI (dashboard) port: **18102** (host) → 8080 (container).

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/traefik/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.
