# Developer Guide

This guide explains how to navigate the repository, follow coding standards, and contribute effectively. It complements [CI/CD](CI-CD) workflow expectations and the [Security Model](Security-Model).

## Repository Layout
- `compose/` – Python utilities that generate `docker-compose.yml` and `haproxy/haproxy.cfg` from plugin metadata.
- `orchestrator/` – Flask application code (blueprints, services, templates, static assets).
- `docker-proxy/` – Hardened reverse proxy for Docker Engine interactions.
- `cli/` – Go source for `leyzenctl` commands.
- `vault_plugins/` – Built-in service plugins (Filebrowser, Paperless) and shared plugin base class.
- `leyzen_common/` – Shared helpers for environment parsing and utilities used by the builder.

## Coding Standards
- Python modules import `from __future__ import annotations`, use explicit typing, and keep functions small. Follow the import ordering and logging patterns already present in services and blueprints.
- Avoid introducing new dependencies without updating the relevant `requirements.txt` files.
- Front-end assets use modern ES modules and Tailwind; edit source files in `orchestrator/styles/` and rebuild via `npm run build:css` when necessary.
- Shell scripts must stay POSIX-compatible and should run through `shellcheck` when modified.

## Development Workflow
1. Fork the repository and create a topic branch from `main`.
2. Copy `env.template` to `.env`, populate secrets, and run `./install.sh` to build `leyzenctl`.
3. Use `./leyzenctl build` and `./leyzenctl start` to validate changes locally; capture logs or screenshots for UI updates.
4. Update documentation in `docs/wiki/` (and the live GitHub Wiki) when behavior changes.
5. Commit using the four-line message format (context, change, testing, impact) and open a pull request.

```bash
# Example local test loop
./leyzenctl build
./leyzenctl start
./leyzenctl status
```

Refer to [Plugins](Plugins) for extension patterns and [FAQ](FAQ) for common troubleshooting steps.

---
← [Previous](CI-CD) | [Home](Home) | [Next](FAQ)
