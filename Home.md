# Leyzen Vault

Leyzen Vault is a modular moving-target defense platform that automatically rebuilds and rotates containerized services on demand. It couples a Flask orchestrator, HAProxy, and a hardened Docker proxy with an extensible plugin framework, enabling operators to run ephemeral deployments with auditable control surfaces.

## What is Moving-Target Defense?

Traditional infrastructure presents static targets that attackers can probe and exploit. Leyzen Vault applies moving-target defense principles by continuously rotating container identities, regenerating configuration artifacts, and minimizing attack surfaces—making it significantly harder for adversaries to establish persistent footholds.

## Core Components

- **Interactive CLI** (`leyzenctl`) – Go-based command-line interface with an interactive TUI dashboard, configuration wizard, and full lifecycle management. See the [`leyzenctl`](leyzenctl) guide for details.
- **Orchestrator dashboard** – Flask web application that authenticates administrators, manages container rotation cycles, and streams real-time telemetry via server-sent events.
- **HAProxy front end** – Auto-generated reverse proxy that applies strict security headers and health checks for each plugin backend.
- **Docker proxy** – Hardened HTTP gateway that enforces bearer-token authentication and restricts Docker socket access through an allowlist.
- **Plugin framework** – Python-based registry system where service definitions live in `vault_plugins/`, allowing new workloads to integrate seamlessly.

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

## Security Philosophy

Leyzen Vault assumes adversaries actively probe static infrastructure. The platform responds by:

- Rotating container identities on a configurable schedule
- Regenerating Docker Compose and HAProxy artifacts on every lifecycle command
- Enforcing defense-in-depth: CSP, CSRF, captcha, proxy trust boundaries, and Docker allowlists
- Minimizing exposed control surfaces while maintaining full observability

Configuration defaults favor least privilege while exposing overrides for advanced operators. Detailed security controls are documented in the [Security Model](Security-Model).

## Documentation

- **[Quickstart](Quickstart)** – Get your environment up and running with step-by-step setup instructions.
- **[Architecture](Architecture)** – Understand service boundaries, rotation flow, and orchestration lifecycle.
- **[Security Model](Security-Model)** – Deep dive into defense-in-depth controls and hardening recommendations.
- **[`leyzenctl`](leyzenctl)** – Complete CLI reference including interactive TUI, wizard, and all commands.
- **[Plugins](Plugins)** – Learn how to author and maintain service extensions for new workloads.
- **[Telemetry](Telemetry)** – Explore metrics collection, dashboards, and rotation history.
- **[Developer Guide](Developer-Guide)** – Repository layout, coding standards, and contribution workflow.
- **[CI/CD](CI-CD)** – Automated testing, release workflows, and deployment practices.
- **[FAQ](FAQ)** – Troubleshooting tips and answers to common questions.

## About the Project

Leyzen Vault is a proof-of-concept project created by **Saad Idrissi**, a French cybersecurity student passionate about secure systems, automation, and digital defense. Licensed under the Business Source License 1.1 (BSL 1.1).

---
← [Previous](FAQ) | [Home](Home) | [Next](Quickstart)
