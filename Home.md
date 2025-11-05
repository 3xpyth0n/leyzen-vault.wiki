# Leyzen Vault

**Version 1.0.0 (Initial Release)**

Leyzen Vault is a secure encrypted file vault that combines end-to-end encryption (E2EE) with moving-target defense (MTD) principles. Files are encrypted client-side using the Web Crypto API (AES-GCM) before being uploaded to the server. The server stores only encrypted data and never has access to encryption keys or decrypted content. Decryption happens entirely in the user's browser when downloading files. This ensures that even if the server is compromised, file contents remain protected.

A hardened Flask orchestrator coordinates Docker lifecycle operations through an allowlisted proxy, while HAProxy front-ends every request with strict security headers. The system demonstrates how moving-target defense principles can be applied to real-world file storage systems without sacrificing observability or operator experience.

## What is Moving-Target Defense?

Traditional infrastructure presents static targets that attackers can probe and exploit. Leyzen Vault applies moving-target defense principles by continuously rotating container identities, regenerating configuration artifacts on every lifecycle command, and minimizing attack surfaces—making it significantly harder for adversaries to establish persistent footholds.

## Core Components

- **Encrypted Vault Service** – The core file storage service with client-side encryption. Files are encrypted in the browser using Web Crypto API (AES-GCM) before upload. The server stores only encrypted data, ensuring zero-knowledge architecture. Container rotation provides moving-target defense.
- **Interactive CLI** (`leyzenctl`) – Go-based command-line interface with an interactive TUI dashboard, configuration wizard, and full lifecycle management. Regenerates Docker Compose and HAProxy artifacts on every command to ensure configuration always reflects the current vault setup. See the [`leyzenctl`](leyzenctl) guide for details.
- **Orchestrator dashboard** – Flask web application that authenticates administrators, manages container rotation cycles, and streams real-time telemetry via server-sent events.
- **HAProxy front end** – Auto-generated reverse proxy that applies strict security headers and health checks for the vault backend.
- **Docker proxy** – Hardened HTTP gateway that enforces bearer-token authentication and restricts Docker socket access through an allowlist.

## Quick Launch

```bash
# Clone and set up
git clone https://github.com/3xpyth0n/leyzen-vault.git
cd leyzen-vault
cp env.template .env
./install.sh

# Start with interactive wizard
./leyzenctl config wizard

# Launch the stack
./leyzenctl start
```

The CLI now includes an interactive TUI dashboard when run without arguments. Use `--no-ui` for headless automation.

## End-to-End Encryption (E2EE)

Leyzen Vault implements true end-to-end encryption:

- **Client-side encryption** – Files are encrypted in the browser using Web Crypto API (AES-GCM) before upload
- **Zero-knowledge architecture** – The server never sees encryption keys or decrypted content
- **Client-side decryption** – Files are decrypted entirely in the user's browser when downloading
- **Secure key management** – Encryption keys are never transmitted to or stored on the server
- **Rotating encryption** – Moving-target defense rotates container instances while maintaining encryption

## Security Philosophy

Leyzen Vault assumes adversaries actively probe static infrastructure. The platform responds by:

- **Dynamic stack composition** – Regenerating Docker Compose and HAProxy artifacts on every lifecycle command so configuration always reflects the current vault setup
- **Rotation-aware control plane** – Promoting one healthy replica at a time, keeping rotation state auditable, and exposing SSE telemetry for dashboards and automations
- **Defense-in-depth defaults** – Captcha-backed authentication, CSP reporting, proxy trust limits, and bearer-token Docker access enabled from the first boot
- **Zero-trust file storage** – No plaintext data stored on the server; all files remain encrypted at rest

Configuration defaults favor least privilege while exposing overrides for advanced operators. Detailed security controls are documented in the [Security Model](Security-Model).

## Documentation

- **[Quickstart](Quickstart)** – Get your environment up and running with step-by-step setup instructions.
- **[Architecture](Architecture)** – Understand service boundaries, rotation flow, and orchestration lifecycle.
- **[Vault](Vault)** – Learn about the encrypted vault service, E2EE architecture, and secure file storage.
- **[Security Model](Security-Model)** – Deep dive into defense-in-depth controls, E2EE, and hardening recommendations.
- **[`leyzenctl`](leyzenctl)** – Complete CLI reference including interactive TUI, wizard, and all commands.
- **[Telemetry](Telemetry)** – Explore metrics collection, dashboards, and rotation history.
- **[Developer Guide](Developer-Guide)** – Repository layout, coding standards, and contribution workflow.
- **[CI/CD](CI-CD)** – Automated testing, release workflows, and deployment practices.
- **[FAQ](FAQ)** – Troubleshooting tips and answers to common questions.

## About the Project

Leyzen Vault is a proof-of-concept project created by **Saad Idrissi**, a French cybersecurity student passionate about secure systems, automation, and digital defense. He created Leyzen Vault as a personal initiative to explore advanced moving-target defense concepts combined with end-to-end encryption for practical infrastructure hardening.

The project is licensed under the Business Source License 1.1 (BSL 1.1). See the [LICENSE](https://github.com/3xpyth0n/leyzen-vault/blob/main/LICENSE) file for details.

---

← [Previous](FAQ) | [Home](Home) | [Next](Quickstart)
