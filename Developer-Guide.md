# Developer Guide

This guide explains how to navigate the repository, follow coding standards, and contribute effectively. It complements the [CI/CD](CI-CD) workflow and [Security Model](Security-Model) documentation. By contributing, you agree to follow the [Code of Conduct](https://github.com/3xpyth0n/leyzen-vault/blob/main/CODE_OF_CONDUCT.md).

## Repository Layout

**Note**: All paths in this section are relative to the repository root.

- `src/compose/` – Python utilities that generate `docker-compose.yml` and `haproxy/haproxy.cfg` for the vault service
- `src/orchestrator/` – Flask application code (blueprints, services, templates, static assets)
- `src/vault/` – Vault service application code (blueprints, services, models, templates, static assets for encrypted file storage)
- `infra/docker-proxy/` – Hardened reverse proxy for Docker Engine interactions
- `tools/cli/` – Go source for `leyzenctl` commands and interactive TUI
- `src/common/` – Shared helpers for environment parsing and utilities used across services

## Contribution Workflow

### Getting Started

1. **Fork** `leyzen-vault` on GitHub and clone your fork locally
2. **Create a topic branch** from `main` with a descriptive name (e.g., `feature/vault-sharing-improvements`)
3. **Commit regularly** following the message guidance below
4. **Test everything** through the project CLI (`./leyzenctl`) before opening a pull request
5. **Open a pull request** from your forked branch back to `main` and request review

Keeping each branch scoped to a single improvement helps reviewers merge your work quickly.

### Local Environment Setup

Follow the installation prerequisites listed in the [README](https://github.com/3xpyth0n/leyzen-vault/blob/main/README.md):

```bash
cp env.template .env
# Edit .env with required secrets
./install.sh  # Build leyzenctl
```

Use `./leyzenctl` for all lifecycle commands (`build`, `start`, `restart`, `stop`, etc.). Direct Docker commands or manual invocations of the Compose builder are unsupported and may leave the generated artifacts inconsistent.

### Testing Expectations

Before submitting a pull request:

- Run `./leyzenctl build` to regenerate images and assets
- Run `./leyzenctl start` (or `./leyzenctl restart` for existing environments) to rebuild the Compose and HAProxy configurations and verify the stack boots without errors
- Inspect the regenerated `docker-compose.yml` and `haproxy/haproxy.cfg` when your change impacts vault service routing or environment handling
- Update relevant pages in the [GitHub Wiki](https://github.com/3xpyth0n/leyzen-vault/wiki) when behavior or workflows change

If automated tests or additional checks become available, include their output in your pull request description.

### Commit Message Convention

We follow a lightweight format for clear history:

- A short, English subject line (≤ 72 characters)
- A body of up to four lines answering:
  1. **Context** – Why the change is needed
  2. **Change** – What was done
  3. **Testing** – Which `./leyzenctl` actions or checks were run
  4. **Impact** – What reviewers or operators should watch for

Example:

```
Refine vault service logging

Vault service errors now appear in CLI output.
Ran ./leyzenctl build and ./leyzenctl start locally.
Expect clearer troubleshooting with no config changes.
```

### Pull Request Checklist

When opening a pull request, please:

- Confirm all commits follow the message convention above
- Reference related issues or discussions so maintainers can track context
- Include screenshots or recordings for user-facing changes to the orchestrator dashboard or TUI
- Note any documentation you updated or intentionally left unchanged
- Mention if the change requires coordination with downstream deployments

Reviewers rely on this information to prioritize and merge contributions.

## Coding Standards

For detailed internal coding guidelines, see [`AGENTS.md`](https://github.com/3xpyth0n/leyzen-vault/blob/main/AGENTS.md) in the main repository. Below is a summary of key practices:

### Python Guidelines

For code in `src/orchestrator/`, `src/vault/`, `infra/docker-proxy/`, and `src/compose/`:

- Keep `from __future__ import annotations` at the top of new modules
- Add precise type hints, docstrings, and descriptive variable names
- Follow existing patterns for helper functions and small, testable methods
- Use dataclasses or typed dictionaries instead of loosely typed structures
- Group imports: standard library, third-party, then local imports

### Configuration and Logging

- Read request-scoped objects through Flask's `current_app.config` helpers
- Avoid storing global mutable state outside service classes
- Use timezone stored in `Settings.timezone` for all timestamps: `datetime.now(settings.timezone)`
- Route operational logs through `FileLogger` and keep secrets out of log messages
- Prefer `.log()` for structured entries; use `.warning()` only for noteworthy anomalies

### Vault Service Development

For code in `src/vault/`:

- Blueprints handle HTTP routes for file operations (`files.py`), authentication (`auth.py`), and security (`security.py`)
- Services encapsulate business logic: `FileStorage`, `AuditService`, `ShareService`, `RateLimiter`
- Models define database schemas for files, shares, and audit logs
- Static assets include JavaScript for client-side encryption (`vault.js`), upload/download handling, and UI components
- Templates provide HTML interfaces for file management and sharing
- Client-side encryption uses Web Crypto API (AES-GCM) - see `static/vault.js` for implementation
- Never store encryption keys on the server; all encryption/decryption happens client-side

### Flask Blueprints & Templates

- Blueprints should only call into services or helpers from `src/orchestrator/services` and `src/orchestrator/blueprints/utils.py`
- Do not access Docker or filesystem resources directly from views
- Prefer returning dictionaries and letting Flask/Jinja render templates
- Templates are hand-authored HTML—respect semantic layout and accessibility cues (ARIA attributes, alt text, button labels)
- Keep inline scripts out of templates; place JS in `static/js` modules

### Front-End Assets

- **JavaScript**: Modules live under `static/js/` using modern ES modules. Use `const`/`let`, async/await, and `fetch`. Shared utilities belong in `static/js/core/` or `static/js/charts/`
- **Styling**: Tailwind utilities are compiled from `styles/tailwind.css` via `npm run build:css`. Edit source files there, not the generated `static/tailwind.css`
- **Assets**: Reference files under `/orchestrator/static/...` in templates and ensure cache-busting via `asset_version`

### Go CLI Development

For code in `tools/cli/`:

- Follow Go naming conventions and package organization
- Keep commands focused and composable
- Use Bubbletea models for TUI components
- Validate configuration inputs before executing Docker commands

### Error Handling

- Raise custom exceptions inheriting from local error base classes (e.g., `DockerProxyError`)
- Surface human-readable messages to the dashboard and CLI
- Guard asynchronous worker loops with targeted `try/except` blocks
- Keep background threads, SSE streaming, and rotation mechanics inside `RotationService`

## Testing & Verification

- For Python syntax safety: `python -m compileall src/orchestrator src/vault infra/docker-proxy src/compose`
- When touching front-end assets: run `npm install` (once) then `npm run build:css` inside `src/orchestrator/` or `src/vault/`
- For Docker Compose or shell scripts: validate with `docker compose config` and `shellcheck` where available
- Manual smoke tests: start the stack with `./leyzenctl start` and visit the orchestrator dashboard to confirm rotation metrics stream, and the vault service to verify file encryption/decryption

## Reporting Issues

Search the [issue tracker](https://github.com/3xpyth0n/leyzen-vault/issues) before filing a new report. When opening an issue, include:

- Clear reproduction steps, including `./leyzenctl` commands executed
- Expected versus actual results
- Relevant logs, screenshots, or generated artifacts

Security issues should be reported privately following the [Security Policy](https://github.com/3xpyth0n/leyzen-vault/blob/main/SECURITY.md).

## Additional Resources

- [Vault](Vault) – Vault service architecture and E2EE implementation
- [FAQ](FAQ) – Common troubleshooting steps
- [CI/CD](CI-CD) – Automated validation and release workflows
- [Architecture](Architecture) – Runtime internals and rotation flow

---

← [Previous](CI-CD) | [Home](Home) | [Next](FAQ)
