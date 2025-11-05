# CI/CD

Leyzen Vault relies on GitHub Actions to enforce syntax safety, importability, and release hygiene. Workflows run on every pull request and publish releases automatically when semantic tags are pushed.

## Continuous Integration

- `.github/workflows/ci.yml` defines two jobs:
  - **Python syntax check** – Installs orchestrator, vault, and docker-proxy dependencies, compiles Python bytecode, and runs `ruff` linting across orchestrator, vault, docker-proxy, and compose packages.
  - **Runtime import validation** – Repeats dependency installation and imports every Python module recursively to catch missing dependencies or syntax errors during import time.
- Both jobs target Python 3.13 on `ubuntu-latest` runners and gate merges into `main`.

```yaml
# Snippet from ci.yml
- name: Validate Python bytecode
  run: python -m compileall orchestrator vault docker-proxy compose
```

## Release Workflow

- `.github/workflows/release.yml` triggers on tags matching `v*.*.*`.
- The workflow extracts the version number, slices the appropriate section from `CHANGELOG.md`, and publishes a GitHub release with `LICENSE`, `CHANGELOG.md`, and `README.md` assets attached.
- Missing changelog sections fail the workflow, ensuring releases stay documented.

## Local Expectations

Before opening a pull request:

- Run `./leyzenctl build` and `./leyzenctl start` to ensure the stack is healthy.
- Capture test evidence and include it in your PR description.
- Update `CHANGELOG.md` under `[Unreleased]` with documentation or feature summaries.

See the [Developer Guide](Developer-Guide) for branch workflow and review guidelines.

---

← [Previous](Telemetry) | [Home](Home) | [Next](Developer-Guide)
