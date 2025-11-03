# Architecture

Leyzen Vault orchestrates a moving-target defense pipeline that rebuilds Docker artifacts, rotates plugin workloads, and front-ends everything with HAProxy. The workflow is deterministic yet intentionally ephemeral—containers are routinely recycled and health-checked to frustrate static reconnaissance.

## System Diagram

```mermaid
graph TD
    A[leyzenctl CLI] --> B[Compose Builder]
    B --> C[Generated docker-compose.yml]
    B --> D[HAProxy Config]
    C --> E[Plugin Services]
    D --> F[HAProxy]
    F --> G[Clients]
    F --> H[Orchestrator]
    H --> I[Docker Proxy]
    I --> E
    H --> J[Rotation Telemetry]
```

- **leyzenctl CLI** parses `.env`, rebuilds Compose/HAProxy artifacts, and shells out to `docker compose` for lifecycle actions. `compose/build.py` merges plugin fragments with the shared base stack before writing `docker-compose.yml`. See [`compose/build.py`](../compose/build.py).
- **HAProxy edge** is rendered via `compose/haproxy_config.py`, adding backend pools, health checks, and security headers derived from plugin metadata.
- **Orchestrator** bootstraps Flask with `ProxyFix`, session hardening, and services for logging, rotation, and telemetry, then spawns background threads to manage container lifecycles.
- **Docker proxy** exposes a token-protected, allowlist-based HTTP facade to the Docker socket so the orchestrator never talks to the daemon directly.
- **Rotation telemetry** caches metrics, uptime history, and container state snapshots for the dashboard’s SSE stream.

## Rotation Loop

1. `leyzenctl` executes `compose/build.py`, which loads `.env`, resolves the active plugin, and combines plugin services with HAProxy, Docker proxy, and orchestrator definitions.
2. The orchestrator starts, loads settings, and initializes `RotationService`, `DockerProxyService`, and `FileLogger` instances. Background workers stop existing containers, shuffle the plugin’s replicas, and promote a single healthy instance.
3. Rotation workers cycle through allowlisted containers at the configured interval, using the Docker proxy to start/stop replicas while updating telemetry history.
4. HAProxy health checks track backend readiness, while the dashboard exposes control endpoints (`start`, `stop`, `rotate`, `kill`) and SSE snapshots for operators.

```bash
# Regenerate artifacts and launch the active plugin
./leyzenctl start
```

Dive into the [Security Model](Security-Model) for control-plane protections and [Telemetry](Telemetry) for monitoring internals.

---

← [Previous](Quickstart) | [Home](Home) | [Next](Security-Model)
