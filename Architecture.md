# Architecture

**Note for users**: This page provides a high-level overview of Leyzen Vault's architecture. For detailed technical documentation including component communication diagrams and startup sequences, see [`docs/ARCHITECTURE.md`](https://github.com/3xpyth0n/leyzen-vault/blob/main/docs/ARCHITECTURE.md) in the main repository.

Leyzen Vault orchestrates a moving-target defense pipeline that rebuilds Docker artifacts, rotates vault container instances, and front-ends everything with HAProxy. The workflow is deterministic yet intentionally ephemeral—containers are routinely recycled and health-checked to frustrate static reconnaissance. Files are encrypted client-side before upload, ensuring the server never sees plaintext data.

**Version 2.0.0** introduces a unified architecture with PostgreSQL database, Vue.js SPA frontend, REST API v2, VaultSpaces workspace system, and Single Sign-On (SSO) authentication. The platform is now a single, autonomous service that performs dynamic container rotation, stores no plaintext data, and enforces a zero-trust approach across all operations.

## System Diagram

```mermaid
graph TD
    A[leyzenctl CLI] --> B[Compose Builder]
    B --> C[Generated docker-compose.yml]
    B --> D[HAProxy Config]
    C --> E[Vault Service Containers]
    D --> F[HAProxy]
    F --> G[Clients/Browsers]
    F --> H[Orchestrator]
    F --> E
    H --> I[Docker Proxy]
    I --> E
    H --> J[Rotation Telemetry]
    G --> K[Vue.js SPA Frontend]
    K --> L[Client-side Encryption]
    L --> M[REST API v2]
    M --> F
    E --> N[PostgreSQL Database]
    E --> O[Encrypted Storage]
    N --> P[VaultSpaces Metadata]
    N --> Q[Users, Files, Audit Logs]
```

- **leyzenctl CLI** parses `.env`, rebuilds Compose/HAProxy artifacts, and shells out to `docker compose` for lifecycle actions. `compose/build.py` generates the vault service configuration along with the shared base stack before writing `docker-compose.yml`. See [`compose/build.py`](../compose/build.py).
- **HAProxy edge** is rendered via `compose/haproxy_config.py`, adding backend pools, health checks, and security headers for the vault service.
- **Vault Service** is the unified encrypted file storage service. Files are encrypted client-side using Web Crypto API (AES-GCM) before upload. The server stores only encrypted data and never has access to encryption keys or decrypted content. Built with Vue.js SPA frontend and REST API v2.
- **PostgreSQL Database** stores all metadata, users, VaultSpaces, files, audit logs, share links, and system data. Schema is automatically created on first startup using SQLAlchemy ORM. Version 2.0.0 requires PostgreSQL 16 for production deployments.
- **Vue.js SPA Frontend** provides a modern, responsive user interface with client-side routing. The frontend handles client-side encryption/decryption and communicates with the backend via REST API v2.
- **REST API v2** provides comprehensive RESTful endpoints with JWT authentication for all operations. Full API documentation is available in the main repository's `docs/API_DOCUMENTATION.md`.
- **VaultSpaces** is a workspace system with personal spaces. Each VaultSpace has its own encryption keys, enabling secure organization and collaboration.
- **Single Sign-On (SSO)** provides authentication through multiple provider types (Google, Microsoft Entra, Slack, Discord, GitLab, OIDC Generic, SAML Generic, Email Magic Link). SSO enables seamless integration with enterprise identity providers and passwordless authentication via email magic links.
- **Orchestrator** bootstraps Flask with `ProxyFix`, session hardening, and services for logging, rotation, and telemetry, then spawns background threads to manage container lifecycles.
- **Docker proxy** exposes a token-protected, allowlist-based HTTP facade to the Docker socket so the orchestrator never talks to the daemon directly.
- **Rotation telemetry** caches metrics, uptime history, and container state snapshots for the dashboard's SSE stream.

## End-to-End Encryption Flow

1. **Client-side encryption** – User selects a file in the Vue.js SPA frontend. The file is encrypted using Web Crypto API (AES-GCM) before upload. The encryption key is generated client-side and never transmitted to the server.
2. **Upload** – Encrypted file data is uploaded to the server via REST API v2. The server stores only the encrypted blob and associated metadata (file ID, size, upload timestamp, VaultSpace ID) in PostgreSQL.
3. **Storage** – Encrypted files are stored in tmpfs volumes (in-memory) and persistent storage volumes. The server never has access to encryption keys or decrypted content. File metadata is stored in PostgreSQL.
4. **VaultSpaces** – Files are organized within VaultSpaces, each with its own encryption keys. VaultSpace keys are encrypted with the user's master key, which is derived using PBKDF2.
5. **Download** – When downloading, the encrypted file is retrieved from storage via REST API v2 and sent to the client. Decryption happens entirely in the browser using the encryption key.
6. **Rotation** – Container instances hosting the vault service are rotated periodically. Encrypted files persist across rotations via shared volumes, while metadata remains in PostgreSQL.

## Rotation Loop

1. `leyzenctl` executes `compose/build.py`, which loads `.env` and generates the vault service configuration along with HAProxy, Docker proxy, orchestrator, and PostgreSQL definitions.
2. PostgreSQL starts first and initializes the database schema automatically using SQLAlchemy ORM.
3. The orchestrator starts, loads settings, and initializes `RotationService`, `DockerProxyService`, and `FileLogger` instances. Background workers stop existing containers, shuffle the vault service replicas, and promote a single healthy instance.
4. Vault service containers start and connect to PostgreSQL for all operations (authentication, file metadata, VaultSpaces, audit logs).
5. Rotation workers cycle through allowlisted vault containers at the configured interval, using the Docker proxy to start/stop replicas while updating telemetry history.
6. HAProxy health checks track backend readiness, while the dashboard exposes control endpoints (`start`, `stop`, `rotate`, `kill`) and SSE snapshots for operators.

```bash
# Regenerate artifacts and launch the vault service
./leyzenctl start
```

Dive into the [Security Model](Security-Model) for control-plane protections and E2EE details, [SSO](SSO) for SSO authentication and provider management, [Vault](Vault) for the vault service architecture, and [Telemetry](Telemetry) for monitoring internals.

---

← [Previous](Quickstart) | [Home](Home) | [Next](Security-Model)
