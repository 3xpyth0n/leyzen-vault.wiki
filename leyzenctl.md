# leyzenctl

`leyzenctl` is the Go-based command-line interface for Leyzen Vault. It provides an interactive TUI dashboard, configuration wizard, and full lifecycle management for the Docker stack. Built with Bubbletea and Lipgloss, the CLI offers both graphical and headless modes.

## Installation

Build the CLI using the provided installer or compile directly:

```bash
./install.sh         # runs go mod tidy and builds ./leyzenctl
go build -o leyzenctl ./cli
```

## Interactive Dashboard (TUI)

Running `leyzenctl` without arguments launches an interactive terminal UI that displays:

- **Live container status** – Real-time view of running containers with health indicators
- **Log streaming** – Tail container logs directly in the terminal
- **Lifecycle controls** – Start, stop, restart, and rotate actions accessible via keyboard shortcuts
- **Configuration viewer** – Browse all environment variables organized by category
- **Automatic initialization** – Empty `.env` files are populated from `env.template` on first run

The TUI supports multiple views accessible via keyboard shortcuts:

- **Dashboard** (default) – Container status and quick actions with context-sensitive footer hints
- **Logs** (`l`) – Stream logs from containers with filtered control characters
- **Config** (`c`) – View and navigate all environment variables organized by logical categories (Vault, Docker Proxy, Filebrowser, Paperless, CSP, Proxy, General). Features include:
  - Password visibility toggle (Space key) to reveal/hide sensitive values (passwords, secrets, tokens, keys)
  - Scrollable viewport with navigation via arrow keys, page up/down, home/end
- **Wizard** (`w`) – Interactive configuration setup with one-field-per-page interface using Previous (`←`) and Next (`→`) arrow keys and progress indicator

To exit the TUI, press **CTRL+C** (requires double-press confirmation to prevent accidental exits when typing in wizard fields). All views display context-sensitive footer hints that update based on the current view.

Use `--no-ui` flag to disable the interactive mode for headless automation and CI pipelines.

```bash
# Launch interactive dashboard
./leyzenctl

# Disable TUI for scripting
./leyzenctl --no-ui start
```

## Lifecycle Commands

All lifecycle commands rebuild Docker Compose and HAProxy artifacts before execution:

- `leyzenctl build` – Run the Python builder to refresh Compose/HAProxy outputs, then `docker compose up -d --build`.
- `leyzenctl start` – Rebuild manifests and start services with `--remove-orphans` to shed stale containers.
- `leyzenctl restart` – Run the build script, `docker compose down`, and bring the stack back online.
- `leyzenctl stop` – Rebuild manifests and stop the stack, preserving volumes.
- `leyzenctl status` – Render `docker ps` output with color-coded statuses and runtime age.

```bash
# Example workflow
./leyzenctl config set VAULT_WEB_REPLICAS 4
./leyzenctl restart
./leyzenctl status
```

## Configuration Management

### Interactive Wizard

The configuration wizard provides a guided setup experience:

```bash
./leyzenctl config wizard
```

The wizard presents configuration fields one at a time with:

- Previous/Next navigation using arrow keys (`←` and `→`)
- Progress indicator showing completion status
- Automatic initialization from `env.template` when `.env` is empty, copying all template variables to enable immediate configuration
- Support for all environment variables in `.env` (dynamically loaded, supporting unlimited variable configuration)
- All fields are optional, allowing flexible configuration for optional values
- Automatic return to dashboard after completion with ephemeral success messages

### Command-Line Configuration

For scripting and automation:

- `leyzenctl config list` – Pretty-print sorted key/value pairs from `.env`.
- `leyzenctl config set KEY VALUE` – Validate input before persisting and attempting a configuration rebuild.

### Environment File Selection

Use `--env-file` to work with alternate environment files:

```bash
./leyzenctl --env-file .env.production start
```

## Architecture

The CLI shells out to `compose/build.py` for manifest regeneration and to `docker compose` for runtime control. Errors from either step exit non-zero so automation can catch failures early. All configuration changes trigger automatic artifact regeneration to ensure consistency.

For detailed setup instructions, see the [Quickstart](Quickstart) guide. To extend the platform, review the [Plugins](Plugins) documentation.

---

← [Previous](Security-Model) | [Home](Home) | [Next](Plugins)
