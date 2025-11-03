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

You have two options for configuring the environment:

### Option 1: Interactive Wizard (Recommended)

The easiest way to set up your environment is using the interactive wizard:

```bash
./leyzenctl config wizard
```

The wizard guides you through all configuration fields one at a time with:
- Previous/Next navigation using arrow keys
- Progress indicator
- Automatic initialization from `env.template` if `.env` is empty

### Option 2: Manual Configuration

Edit `.env` directly. At minimum, set `VAULT_USER`, `VAULT_PASS`, `VAULT_SECRET_KEY`, and `DOCKER_PROXY_TOKEN`. Plugin selection and rotation intervals default to the bundled Filebrowser demo but can be tuned:

```bash
# Example minimal overrides inside .env
VAULT_SERVICE=filebrowser
VAULT_WEB_REPLICAS=3
VAULT_ROTATION_INTERVAL=120
PROXY_TRUST_COUNT=1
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

## Interactive Dashboard

The CLI now includes an interactive terminal UI. Simply run `leyzenctl` without arguments to launch a dashboard with:

- Live container status and health indicators
- Stream logs directly in the terminal
- Quick lifecycle controls (start, stop, restart, rotate)
- Configuration viewer with organized environment variables

Use `--no-ui` for headless automation:
```bash
./leyzenctl --no-ui start
```

## Day-to-Day Commands

- `./leyzenctl` – Launch interactive TUI dashboard (or use `--no-ui` for CLI-only mode)
- `./leyzenctl restart` – Regenerate manifests, stop the stack, then bring up fresh replicas
- `./leyzenctl status` – Inspect running containers with colorized health output
- `./leyzenctl stop` – Gracefully tear down services while preserving volumes

Consult [Architecture](Architecture) to understand what each command orchestrates behind the scenes and [`leyzenctl`](leyzenctl) for complete CLI reference and TUI details.

---
← [Previous](Home) | [Home](Home) | [Next](Architecture)
