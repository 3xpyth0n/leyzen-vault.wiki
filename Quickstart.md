# Quickstart

This guide prepares a local workstation to run Leyzen Vault with rotating services. It assumes Docker Desktop or Engine with Compose v2 is installed and that you plan to operate the stack through the bundled `leyzenctl` CLI.

## Prerequisites
- Docker Engine with the `docker compose` plugin and permission to access the Docker socket.
- Python 3.11+ for manifest generation and orchestrator runtime assets.
- Go 1.22+ to compile the CLI (handled automatically by `install.sh`).
- Optional: Node.js if you intend to rebuild Tailwind assets for the dashboard.

```bash
# Clone and bootstrap the repository
git clone https://github.com/3xpyth0n/leyzen-vault.git
cd leyzen-vault
cp env.template .env
./install.sh
```

## Configure Environment
Edit `.env` before running the stack. At minimum set `VAULT_USER`, `VAULT_PASS`, `VAULT_SECRET_KEY`, and `DOCKER_PROXY_TOKEN`. Plugin selection and rotation intervals default to the bundled Filebrowser demo but can be tuned via:

```bash
# Example minimal overrides inside .env
VAULT_SERVICE=filebrowser
VAULT_WEB_REPLICAS=3
VAULT_ROTATION_INTERVAL=120
PROXY_TRUST_COUNT=1
```

Use the interactive wizard to populate secrets or update settings:

```bash
./leyzenctl config wizard
```

## First Run
1. Rebuild configuration artifacts and images:
   ```bash
   ./leyzenctl build
   ```
2. Launch the stack:
   ```bash
   ./leyzenctl start
   ```
3. Sign in at `http://localhost:8080/orchestrator` using the `.env` credentials. The dashboard starts rotation workers after authentication so telemetry feeds immediately.

## Day-to-Day Commands
- `./leyzenctl restart` – Regenerate manifests, stop the stack, then bring up fresh replicas.
- `./leyzenctl status` – Inspect running containers with colorized health output.
- `./leyzenctl stop` – Gracefully tear down services while preserving volumes.

Consult [Architecture](Architecture) to understand what each command orchestrates behind the scenes and [`leyzenctl`](leyzenctl) for extended CLI options.

---
← [Previous](Home) | [Home](Home) | [Next](Architecture)
