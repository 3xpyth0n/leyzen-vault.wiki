# Leyzen Vault

Leyzen Vault is a modular moving-target defense platform that rebuilds and rotates containerized services on demand. It couples a Flask orchestrator, HAProxy, and a hardened Docker proxy with a plugin framework so operators can run ephemeral deployments with auditable control surfaces.

## Core Architecture Components
- **Orchestrator dashboard** – Flask application that authenticates administrators, rotates plugin containers, and streams telemetry via server-sent events. See [Architecture](Architecture) for the full rotation flow.
- **`leyzenctl` CLI** – Go-based command runner that regenerates Docker Compose and HAProxy artifacts before executing lifecycle commands. Review the [Quickstart](Quickstart) and [`leyzenctl`](leyzenctl) guides to get started.
- **HAProxy edge** – Auto-generated front end that applies strict security headers and health checks for each plugin backend.
- **Docker proxy** – Allowlist-based HTTP gateway that drops privileges to the Docker socket and enforces bearer-token authentication.
- **Plugin registry** – Python packages under `vault_plugins/` that declare service topology, health checks, and container naming for rotation.

```bash
# Launch Leyzen Vault from a fresh checkout
./install.sh        # build the leyzenctl binary
./leyzenctl start   # regenerate configs and boot the stack
```

## Security Philosophy
Leyzen Vault assumes adversaries probe static infrastructure. The platform responds by rotating container identities, minimizing exposed control surfaces, and layering CSRF, captcha, CSP reporting, and proxy trust boundaries. Configuration defaults favor least privilege while exposing overrides for advanced operators—details live in the [Security Model](Security-Model).

## Documentation Map
- [Quickstart](Quickstart) – Environment setup and first rotation.
- [Architecture](Architecture) – Service boundaries, rotation loop, and orchestration lifecycle.
- [Security Model](Security-Model) – Defense-in-depth controls and hardening advice.
- [`leyzenctl`](leyzenctl) – CLI commands, configuration helpers, and environment variables.
- [Plugins](Plugins) – Authoring and maintaining service extensions.
- [Telemetry](Telemetry) – Metrics collection, dashboards, and rotation history.
- [CI/CD](CI-CD) – Automated testing, release workflows, and tagging expectations.
- [Developer Guide](Developer-Guide) – Repository layout, coding standards, and contribution workflow.
- [FAQ](FAQ) – Troubleshooting and operational tips.

---
← [Previous](FAQ) | [Home](Home) | [Next](Quickstart)
