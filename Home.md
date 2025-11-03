# Leyzen Vault

Leyzen Vault is a modular moving-target defense orchestrator that automates ephemeral container rotation across pluggable workloads. A hardened Flask orchestrator coordinates Docker lifecycle operations through an allowlisted proxy, while HAProxy front-ends every request with strict security headers. The system demonstrates how moving-target defense principles can be applied to real-world stacks without sacrificing observability or operator experience.

## What is Moving-Target Defense?

Traditional infrastructure presents static targets that attackers can probe and exploit. Leyzen Vault applies moving-target defense principles by continuously rotating container identities, regenerating configuration artifacts on every lifecycle command, and minimizing attack surfaces—making it significantly harder for adversaries to establish persistent footholds.

## Core Components

- **Interactive CLI** (`leyzenctl`) – Go-based command-line interface with an interactive TUI dashboard, configuration wizard, and full lifecycle management. Regenerates Docker Compose and HAProxy artifacts on every command to ensure configuration always reflects the active plugin. See the [`leyzenctl`](leyzenctl) guide for details.
- **Orchestrator dashboard** – Flask web application that authenticates administrators, manages container rotation cycles, and streams real-time telemetry via server-sent events.
- **HAProxy front end** – Auto-generated reverse proxy that applies strict security headers and health checks for each plugin backend.
- **Docker proxy** – Hardened HTTP gateway that enforces bearer-token authentication and restricts Docker socket access through an allowlist.
- **Plugin framework** – Python-based registry system where service definitions live in `vault_plugins/`, allowing new workloads to slot into the rotation loop with minimal boilerplate.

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

- **Dynamic stack composition** – Regenerating Docker Compose and HAProxy artifacts on every lifecycle command so configuration always reflects the active plugin
- **Rotation-aware control plane** – Promoting one healthy replica at a time, keeping rotation state auditable, and exposing SSE telemetry for dashboards and automations
- **Defense-in-depth defaults** – Captcha-backed authentication, CSP reporting, proxy trust limits, and bearer-token Docker access enabled from the first boot
- **Extensible plugin model** – Service definitions in Python packages under `vault_plugins/`, allowing new workloads to integrate seamlessly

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

Leyzen Vault is a proof-of-concept project created by **Saad Idrissi**, a French cybersecurity student passionate about secure systems, automation, and digital defense. He created Leyzen Vault as a personal initiative to explore advanced moving-target defense concepts and practical infrastructure hardening.

The project is licensed under the Business Source License 1.1 (BSL 1.1). See the [LICENSE](https://github.com/3xpyth0n/leyzen-vault/blob/main/LICENSE) file for details.

---

← [Previous](FAQ) | [Home](Home) | [Next](Quickstart)
