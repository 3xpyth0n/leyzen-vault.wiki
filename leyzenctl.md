# leyzenctl

`leyzenctl` is the Go-based command-line interface for Leyzen Vault. It validates prerequisites, rebuilds Docker artifacts, and proxies lifecycle commands to `docker compose`. All operational workflows rely on this binary.

## Installation
Build the CLI with the provided installer or directly through Go:

```bash
./install.sh         # runs go mod tidy and builds ./leyzenctl
go build -o leyzenctl ./cli
```

## Lifecycle Commands
- `leyzenctl build` – Run the Python builder to refresh Compose/HAProxy outputs, then `docker compose up -d --build`.
- `leyzenctl start` – Rebuild manifests and start services with `--remove-orphans` to shed stale containers.
- `leyzenctl restart` – Run the build script, `docker compose down`, and bring the stack back online.
- `leyzenctl stop` – Rebuild manifests and stop the stack, preserving volumes.
- `leyzenctl status` – Render `docker ps` output with color-coded statuses and runtime age.

```bash
# Example command sequence
./leyzenctl config set VAULT_WEB_REPLICAS 4
./leyzenctl restart
./leyzenctl status
```

## Configuration Helpers
- `leyzenctl config list` – Pretty-print sorted key/value pairs from `.env`.
- `leyzenctl config set KEY VALUE` – Validate input (presence, numeric ranges, password length) before persisting and attempting a configuration rebuild.
- `leyzenctl config wizard` – Launch the interactive survey for core settings (plugin, replicas, password, rotation interval, Docker network).

The CLI shells out to `compose/build.py` for manifest regeneration and to `docker compose` for runtime control. Errors from either step exit non-zero so automation can catch failures early. See [Quickstart](Quickstart) for environment prep and [Plugins](Plugins) for adding new workloads.

---
← [Previous](Security-Model) | [Home](Home) | [Next](Plugins)
