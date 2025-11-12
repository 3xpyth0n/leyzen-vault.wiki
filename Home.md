# Leyzen Vault

**Version 2.0.0 (Major Release)**

Leyzen Vault is a unified, autonomous encrypted file vault that combines end-to-end encryption (E2EE) with moving-target defense (MTD) principles. Files are encrypted client-side using the Web Crypto API (AES-GCM) before being uploaded to the server. The server stores only encrypted data and never has access to encryption keys or decrypted content. Decryption happens entirely in the user's browser when downloading files. This ensures that even if the server is compromised, file contents remain protected.

A hardened Flask orchestrator coordinates Docker lifecycle operations through an allowlisted proxy, while HAProxy front-ends every request with strict security headers. The system demonstrates how moving-target defense principles can be applied to real-world file storage systems without sacrificing observability or operator experience.

**Version 2.0.0** represents a complete redesign and unification of the platform. Leyzen Vault is now a single, autonomous service—a next-generation encrypted file vault built on Moving Target Defense and client-side encryption. It performs dynamic container rotation, stores no plaintext data, and enforces a zero-trust approach across all operations.

## What is Moving-Target Defense?

Traditional infrastructure presents static targets that attackers can probe and exploit. Leyzen Vault applies moving-target defense principles by continuously rotating container identities, regenerating configuration artifacts on every lifecycle command, and minimizing attack surfaces—making it significantly harder for adversaries to establish persistent footholds.

## Core Components

- **Encrypted Vault Service** – The unified file storage service with client-side encryption. Files are encrypted in the browser using Web Crypto API (AES-GCM) before upload. The server stores only encrypted data, ensuring zero-knowledge architecture. Container rotation provides moving-target defense. Built with Vue.js SPA frontend and REST API v2.
- **PostgreSQL Database** – Secure database storage for all metadata, users, VaultSpaces, files, audit logs, and system data. Schema is automatically created on first startup using SQLAlchemy ORM.
- **VaultSpaces** – Workspace system with personal spaces. Each VaultSpace has its own encryption keys, enabling secure organization and collaboration.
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
- **[API Access & Automation](API-Access)** – Complete guide to API access, API keys, and automation workflows (n8n, scripts, integrations).
- **[Security Model](Security-Model)** – Deep dive into defense-in-depth controls, E2EE, and hardening recommendations.
- **[SSO](SSO)** – Complete guide to Single Sign-On (SSO) authentication, provider management, Email Magic Link, and domain rules.
- **[`leyzenctl`](leyzenctl)** – Complete CLI reference including interactive TUI, wizard, and all commands.
- **[Telemetry](Telemetry)** – Explore metrics collection, dashboards, and rotation history.
- **[Developer Guide](Developer-Guide)** – Repository layout, coding standards, and contribution workflow.
- **[CI/CD](CI-CD)** – Automated testing, release workflows, and deployment practices.
- **[FAQ](FAQ)** – Troubleshooting tips and answers to common questions.

## Version 2.0.0 Release

**Version 2.0.0** marks a major milestone in the evolution of Leyzen Vault. This release represents a complete redesign and unification of the platform:

### Key Changes

- **PostgreSQL Database** – Complete migration from file-based storage to PostgreSQL for all metadata, users, VaultSpaces, files, audit logs, and system data
- **Vue.js SPA Frontend** – Complete frontend rewrite with Vue.js 3, Vite, Vue Router, and Pinia for state management
- **REST API v2** – Comprehensive RESTful API with JWT authentication for all operations
- **VaultSpaces** – Workspace system with personal spaces, each with its own encryption keys
- **Enterprise Features** – SSO support with multiple provider types (Google, Microsoft Entra, Slack, Discord, GitLab, OIDC Generic, SAML Generic, Email Magic Link), Admin Dashboard with enhanced statistics and quota management, API Key Management, and more
- **Enhanced Security** – JWT authentication, PBKDF2-based master key derivation, hierarchical key management, and enhanced audit logging
- **Admin Dashboard** – Comprehensive admin dashboard with user management, system settings, analytics, quota alerts, and recent activity tracking

### Unified Architecture

Leyzen Vault v2.0.0 is now a single, autonomous service—a next-generation encrypted file vault built on Moving Target Defense and client-side encryption. It performs dynamic container rotation, stores no plaintext data, and enforces a zero-trust approach across all operations.

For detailed release notes, see the [CHANGELOG](https://github.com/3xpyth0n/leyzen-vault/blob/main/CHANGELOG.md) in the main repository.

## Unreleased Features

The following features are currently in development and will be available in future releases. These features are documented in the [CHANGELOG](https://github.com/3xpyth0n/leyzen-vault/blob/main/CHANGELOG.md) under the `[Unreleased]` section:

### Password Change with Automatic Key Re-encryption

- **Automatic VaultSpace Key Re-encryption**: Password change automatically re-encrypts all VaultSpace keys with the new master key before updating the password. This ensures that all encrypted files remain accessible after password change.
- **Password Verification**: Added verification step to ensure the current password can decrypt at least one VaultSpace key before proceeding with password change. Prevents password change with incorrect password.

### Admin Dashboard Enhancements

- **Enhanced Dashboard Statistics**: Improved admin dashboard with enriched statistics including user role breakdown, storage usage progress bars, and average metrics per user. Added visual indicators for disk storage usage with percentage display and color-coded warnings.
- **Recent Activity Overview**: New "Recent Activity" section displaying the 3 most recent audit log entries with success/failure indicators, timestamps, and quick access to full audit logs.
- **Top Users by Storage**: New "Top Users by Storage" card showing the 3 users with highest storage consumption, including visual progress bars and quick navigation to user management.
- **Quota Alerts**: New "Quota Alerts" section displaying users approaching their storage limits (≥80% usage) with visual warnings and percentage indicators for proactive quota management.
- **Quick Stats Cards**: Added clickable quick stats cards for API Keys and SSO Providers with summary information and direct navigation to respective management sections.
- **Dashboard Refresh**: Added manual refresh button and last update timestamp indicator for real-time statistics monitoring.
- **Improved UX**: Enhanced user experience with clickable cards, better visual hierarchy, and responsive grid layout for better information density.

### Admin Panel Migration

- **User Management Migration**: Migrated all user management functionalities from `/account` page to the Admin Panel's "Users" tab.
- **User Invitations Migration**: Migrated invitation management system from `/account` page to the Admin Panel's "Users" tab. Admins can now create, view, resend, and cancel user invitations directly from the centralized admin interface.
- **Domain Rules Migration**: Migrated domain rules management from `/account` page to the Admin Panel's "Authentication" tab. Domain rules for SSO authentication are now managed alongside SSO provider configuration for better organization and workflow.
- **Centralized Admin Interface**: Removed the "Administration" section from the `/account` page, centralizing all administrative actions in the dedicated Admin Panel for improved organization and user experience. All admin functionalities are now accessible through the Admin Panel's dedicated tabs.

### Single Sign-On (SSO)

- **SSO Provider Management**: Complete SSO provider management system with support for multiple provider types (Google, Microsoft Entra, Slack, Discord, GitLab, OIDC Generic, SAML Generic, Email Magic Link). Admins can create, edit, activate/deactivate, and delete SSO providers through the admin panel.
- **Provider Type Presets**: Intuitive provider creation with predefined configurations for popular SSO providers, simplifying setup with provider-specific fields and automatic endpoint configuration.
- **Email Magic Link Authentication**: Passwordless authentication via email magic links. Users receive a secure link via email to authenticate without a password. Includes link expiry management.
- **Provider Validation**: Comprehensive validation system ensuring provider name uniqueness and preventing multiple active providers of the same preset type (e.g., only one active Google provider at a time).
- **Password Authentication Toggle**: System-wide toggle to disable password authentication and CAPTCHA. When disabled, requires at least one active SSO provider (including Email Magic Link). Existing users can authenticate via SSO providers that map to their email address.
- **SSO Callback Handling**: Robust callback handling for all SSO provider types with proper error handling and user feedback. Automatic redirect to dashboard on successful authentication.
- **SMTP Configuration Testing**: Built-in SMTP configuration testing for Email Magic Link providers with detailed error feedback and status indicators in the admin panel.

For more information about SSO configuration and usage, see the [Security Model](Security-Model) documentation.

## About the Project

Leyzen Vault is a proof-of-concept project created by **Saad Idrissi**, a French cybersecurity student passionate about secure systems, automation, and digital defense. He created Leyzen Vault as a personal initiative to explore advanced moving-target defense concepts combined with end-to-end encryption for practical infrastructure hardening.

The project is licensed under the Business Source License 1.1 (BSL 1.1). See the [LICENSE](https://github.com/3xpyth0n/leyzen-vault/blob/main/LICENSE) file for details.

---

← [Previous](FAQ) | [Home](Home) | [Next](Quickstart)
