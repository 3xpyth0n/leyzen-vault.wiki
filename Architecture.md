# Architecture

**Note for users**: This page provides a high-level overview of Leyzen Vault's architecture. For detailed technical documentation including component communication diagrams and startup sequences, see [`docs/ARCHITECTURE.md`](https://github.com/3xpyth0n/leyzen-vault/blob/main/docs/ARCHITECTURE.md) in the main repository.

Leyzen Vault orchestrates a moving-target defense pipeline that rebuilds Docker artifacts, rotates vault container instances, and front-ends everything with HAProxy. The workflow is deterministic yet intentionally ephemeral—containers are routinely recycled and health-checked to frustrate static reconnaissance. Files are encrypted client-side before upload, ensuring the server never sees plaintext data.

## System Diagram

```mermaid
graph TD
    A[leyzenctl CLI] --> B[Compose Builder]
    B --> C[Generated docker-compose.yml]
    B --> D[HAProxy Config]
    C --> E[Vault Service Containers]
    D --> F[HAProxy]
    F --> G[Clients]
    F --> H[Orchestrator]
    F --> E
    H --> I[Docker Proxy]
    I --> E
    H --> J[Rotation Telemetry]
    G --> K[Client-side Encryption]
    K --> F
    F --> L[Encrypted Storage]
```

- **leyzenctl CLI** parses `.env`, rebuilds Compose/HAProxy artifacts, and shells out to `docker compose` for lifecycle actions. `compose/build.py` generates the vault service configuration along with the shared base stack before writing `docker-compose.yml`. See [`compose/build.py`](../compose/build.py).
- **HAProxy edge** is rendered via `compose/haproxy_config.py`, adding backend pools, health checks, and security headers for the vault service.
- **Vault Service** is the core encrypted file storage service. Files are encrypted client-side using Web Crypto API (AES-GCM) before upload. The server stores only encrypted data and never has access to encryption keys or decrypted content.
- **Orchestrator** bootstraps Flask with `ProxyFix`, session hardening, and services for logging, rotation, and telemetry, then spawns background threads to manage container lifecycles.
- **Docker proxy** exposes a token-protected, allowlist-based HTTP facade to the Docker socket so the orchestrator never talks to the daemon directly.
- **Rotation telemetry** caches metrics, uptime history, and container state snapshots for the dashboard's SSE stream.

## End-to-End Encryption Flow

1. **Client-side encryption** – User selects a file in the browser. The file is encrypted using Web Crypto API (AES-GCM) before upload. The encryption key is generated client-side and never transmitted to the server.
2. **Upload** – Encrypted file data is uploaded to the server. The server stores only the encrypted blob and associated metadata (file ID, size, upload timestamp).
3. **Storage** – Encrypted files are stored on disk. The server never has access to encryption keys or decrypted content.
4. **Download** – When downloading, the encrypted file is retrieved from storage and sent to the client. Decryption happens entirely in the browser using the encryption key.
5. **Rotation** – Container instances hosting the vault service are rotated periodically. Encrypted files persist across rotations via shared volumes.

## Rotation Loop

1. `leyzenctl` executes `compose/build.py`, which loads `.env` and generates the vault service configuration along with HAProxy, Docker proxy, and orchestrator definitions.
2. The orchestrator starts, loads settings, and initializes `RotationService`, `DockerProxyService`, and `FileLogger` instances. Background workers stop existing containers, shuffle the vault service replicas, and promote a single healthy instance.
3. Rotation workers cycle through allowlisted vault containers at the configured interval, using the Docker proxy to start/stop replicas while updating telemetry history.
4. HAProxy health checks track backend readiness, while the dashboard exposes control endpoints (`start`, `stop`, `rotate`, `kill`) and SSE snapshots for operators.

```bash
# Regenerate artifacts and launch the vault service
./leyzenctl start
```

Dive into the [Security Model](Security-Model) for control-plane protections and E2EE details, [Vault](Vault) for the vault service architecture, and [Telemetry](Telemetry) for monitoring internals.

---

← [Previous](Quickstart) | [Home](Home) | [Next](Security-Model)
