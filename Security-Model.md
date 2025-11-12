# Security Model

Leyzen Vault implements a defense-in-depth security architecture to protect the orchestrator, rotation control plane, and vault service. The system assumes HAProxy terminates TLS in front of the stack, but every component exposes configuration overrides for hardened environments.

## Security Philosophy

The platform assumes adversaries actively probe static infrastructure. Leyzen Vault responds by:

1. **Rotating container identities** – Minimizing the window for persistent exploitation
2. **Regenerating configuration artifacts** – Every lifecycle command rebuilds Compose and HAProxy configs
3. **Minimizing attack surfaces** – Strict allowlists, privilege separation, and authenticated control planes
4. **Enforcing multiple security layers** – No single point of failure in the security model
5. **End-to-end encryption** – Files encrypted client-side before upload, ensuring zero-knowledge architecture

## End-to-End Encryption (E2EE)

Leyzen Vault implements true end-to-end encryption to protect file contents at rest and in transit.

### Client-Side Encryption

- **Encryption before upload** – Files are encrypted in the user's browser using Web Crypto API (AES-GCM) before being uploaded to the server
- **Key generation** – Encryption keys are generated client-side using cryptographically secure random number generators
- **Key management** – Encryption keys are never transmitted to or stored on the server
- **Zero-knowledge architecture** – The server never sees encryption keys or decrypted content

### Server-Side Storage

- **Encrypted data only** – The server stores only encrypted file blobs and associated metadata (file ID, size, upload timestamp)
- **No plaintext** – No decrypted file contents are ever stored on the server
- **No key storage** – Encryption keys are never stored on the server
- **Integrity verification** – Files are verified using SHA-256 hashes to detect tampering

### Client-Side Decryption

- **Download flow** – Encrypted files are retrieved from storage and sent to the client
- **Browser decryption** – Decryption happens entirely in the user's browser using the encryption key
- **Secure key transmission** – Keys are embedded in share URLs (as URL fragments) or stored client-side, never transmitted in plaintext
- **No server-side decryption** – The server never performs decryption operations

### Encryption Key Rotation

- **Per-file keys** – Each file is encrypted with its own unique encryption key
- **VaultSpace keys** – Each VaultSpace has its own encryption key, which is encrypted with the user's master key
- **Master key derivation** – User master keys are derived using PBKDF2 with per-user salts for enhanced security
- **Key rotation** – New uploads use fresh encryption keys, ensuring forward secrecy
- **Share link security** – Share links embed encryption keys in URL fragments, making them accessible only to users with the full URL
- **Hierarchical key management** – VaultSpace keys and file keys are all encrypted with user master keys, creating a secure key hierarchy

### Security Benefits

- **Server compromise resilience** – Even if the server is compromised, file contents remain protected because encryption keys are not stored on the server
- **Data privacy** – The server operator cannot read file contents
- **Regulatory compliance** – E2EE helps meet requirements for data protection and privacy
- **Moving-target defense** – Combined with container rotation, E2EE provides multiple layers of security

## Perimeter and Transport Controls

### Reverse Proxy Protection

- Flask requests are normalized through Werkzeug's `ProxyFix` middleware with a configurable trust hop count (`PROXY_TRUST_COUNT`), preventing spoofed forwarding headers
- The orchestrator is designed to run behind a trusted reverse proxy (HAProxy or similar)
- Client IP detection respects `X-Forwarded-For` only for routable addresses, falling back to Flask's remote address to reduce spoofing risk

### Session Security

- Session cookies are marked `HttpOnly`, `SameSite=Lax`, and `Secure` by default
- The `VAULT_SESSION_COOKIE_SECURE` flag can be set to `false` for HTTP-only deployments (not recommended for production)
- Secret keys (`VAULT_SECRET_KEY`) are required at startup and must meet minimum complexity requirements

### Security Headers

The orchestrator injects strict security headers on every response:

- **Content Security Policy (CSP)** – Forbids inline scripts and restricts third-party origins except vetted CDNs
- **Referrer Policy** – Controls referrer information leakage
- **X-Frame-Options** – Prevents clickjacking attacks
- **Report-To** – Routes CSP violation reports to dedicated endpoints

CSP violation reports stream to `/orchestrator/csp-violation-report-endpoint`, which enforces payload size limits and per-IP rate caps to prevent log injection or flooding attacks.

```bash
# Verify security headers are present
curl -I http://localhost:8080/orchestrator | grep -E 'Content-Security-Policy|Report-To|X-Frame-Options'
```

## Authentication & Human Verification

### Credential Management

- User accounts are stored in PostgreSQL database with PBKDF2-hashed passwords
- Passwords are hashed using PBKDF2 with per-user salts for enhanced security
- Master keys are derived from user passwords using PBKDF2
- Plaintext passwords are never persisted or logged
- On first startup, visit `/setup` to create your superadmin account
- Password change with automatic key re-encryption ensures all VaultSpace keys are re-encrypted with the new master key before updating the password
- Password verification ensures the current password can decrypt at least one VaultSpace key before proceeding with password change

### Single Sign-On (SSO)

Leyzen Vault supports Single Sign-On (SSO) authentication through multiple provider types:

- **OAuth2 Providers** – Google, Slack, Discord, GitLab, Generic OAuth2
- **OpenID Connect (OIDC)** – Microsoft Entra, Generic OIDC
- **SAML 2.0** – Generic SAML providers
- **Email Magic Link** – Passwordless authentication via email magic links

#### SSO Security

- **Callback URL Validation** – Callback URLs are validated against `VAULT_URL` to prevent Host header injection attacks
- **Host Header Validation** – Host header is validated against `VAULT_URL` to prevent Host header injection
- **Token Security** – Authorization codes and access tokens are handled securely and never exposed to clients
- **CSRF Protection** – SSO callback endpoints are protected against CSRF attacks
- **Provider Validation** – Provider names must be unique, and only one active provider of the same preset type is allowed
- **Domain Rules** – Domain rules map email domains to SSO providers, enabling domain-based authentication

#### Email Magic Link Security

- **Token Security** – Magic link tokens are cryptographically secure and time-limited
- **Single Use** – Magic link tokens are single-use and invalidated after successful authentication
- **Email Verification** – Email Magic Link requires email verification (users must have a valid email address)
- **SMTP Security** – SMTP connections should use TLS/SSL for secure email delivery
- **Link Expiry** – Short expiry times (10 minutes) reduce the risk of unauthorized access
- **SMTP Configuration Testing** – Built-in SMTP configuration testing for Email Magic Link providers with detailed error feedback

#### Password Authentication Toggle

- **System-wide Toggle** – Administrators can disable password authentication and CAPTCHA, requiring users to authenticate via SSO providers only
- **At Least One Active Provider** – If password authentication is disabled, at least one active SSO provider (including Email Magic Link) must be active
- **Existing Users** – Existing users can still authenticate via SSO providers that map to their email address
- **New Users** – New users must use SSO authentication (password registration is disabled)

For detailed SSO configuration and usage, see the [SSO](SSO) documentation.

### JWT Authentication

- **JWT tokens** – API endpoints use JWT-based authentication with token refresh and blacklist support
- **Token security** – JWT tokens are signed with a secret key and include expiration times
- **Token refresh** – Refresh tokens allow secure token renewal without re-authentication
- **Token blacklist** – Revoked tokens are blacklisted to prevent reuse
- **Session-based auth** – Web interface uses session-based authentication alongside JWT for API access

### CSRF Protection

- Login forms issue single-use CSRF tokens with configurable time-to-live (TTL)
- Tokens are required for captcha refreshes and login POST requests
- Tokens are retired immediately after successful use
- SSO callback endpoints are protected against CSRF attacks

### Human Verification (Captcha)

- Captcha challenges are generated server-side with PNG (Pillow) or hardened SVG fallback rendering
- Captcha solutions are cached server-side and invalidated after verification
- Repeated failures trigger IP-scoped rate limiting with a five-minute backoff window
- Email verification is required for new user accounts
- Captcha can be disabled when SSO is enabled (password authentication toggle)

### Rate Limiting

Failed login attempts are tracked per client IP address. After exceeding the threshold, subsequent attempts are blocked for five minutes to prevent automated credential guessing. Magic link requests are rate-limited to prevent abuse.

## Docker Control Plane Guardrails

### Docker Proxy Authentication

The `docker-proxy` service enforces strict access controls:

- **Bearer token authentication** – All requests must include a valid `DOCKER_PROXY_TOKEN`
- **Endpoint allowlist** – Only `inspect`, `start`, `stop`, `wait`, and `unpause` operations are permitted
- **Container name filtering** – Container names must match an allowlist derived from vault container names

### Control Action Auditing

- Every Docker control action is logged with the originating client IP address
- `DockerProxyService` caches inspect payloads with short TTLs to minimize proxy traffic while avoiding stale state
- Unauthorized requests are logged and rejected server-side

### State Transition Validation

Dashboard control endpoints validate state transitions to prevent unsafe operations:

- `kill` operations cannot run while rotation is active
- `rotate` requires an active rotation loop
- Container lifecycle operations wait for health checks before promotion

## Rotation and Telemetry Safety

### Rotation Loop Protections

- `RotationService` ensures only one replica remains active at any time
- New containers must pass health checks before being promoted
- Rotation pauses automatically if the Docker proxy becomes unavailable
- Rotation state is auditable through telemetry snapshots

### Telemetry Data Management

- `RotationTelemetry` snapshots CPU, memory, and network rates at configured intervals
- Historical data is pruned to bounded time windows (60 seconds for metrics, 5 minutes for container state)
- Log entries are sanitized to remove control characters, preventing log injection attacks

## Vulnerability Reporting

Leyzen Vault takes the security of the platform and downstream operators seriously. If you discover a security vulnerability, please report it privately using the channel below:

- **[GitHub Security Advisories](https://github.com/3xpyth0n/leyzen-vault/security/advisories/new)** – Preferred channel for encrypted communication and tracking remediation

**Do not** open public GitHub issues, pull requests, or discussions for security reports. We will coordinate with you on fix timelines and public disclosure after a mitigation is available.

### What to Include

To help us triage quickly, please share:

- A description of the issue and the potential impact
- Steps to reproduce, including the `./leyzenctl` commands or configuration used
- Any logs, stack traces, or proof-of-concept exploits that demonstrate the vulnerability

### Response Timeline

- **Acknowledgement:** Within 2 business days of receiving your report
- **Initial assessment:** Within 5 business days. We may contact you for additional information or reproduction steps
- **Fix or mitigation:** Targeted within 30 days for high-impact issues and 90 days for lower-severity findings

We will keep you informed of our progress and coordinate disclosure once a fix or mitigation is ready.

### Supported Versions

The `main` branch and the most recent tagged release receive security patches. Older tags and forks may remain available for reference but do not receive fixes. When in doubt, upgrade to the latest release before requesting support.

## VaultSpace Key Management

### Hierarchical Key Structure

- **User Master Keys** – Derived from user passwords using PBKDF2 with per-user salts
- **VaultSpace Keys** – Each VaultSpace has its own encryption key, encrypted with the user's master key
- **File Keys** – Each file has its own encryption key, encrypted with the VaultSpace key
- **Key Encryption** – All keys are encrypted before storage, ensuring the server never sees plaintext keys
- **Key Derivation** – Master keys are derived using PBKDF2 with configurable iteration counts for enhanced security

### Key Storage

- VaultSpace keys and file keys are stored in PostgreSQL database, encrypted with user master keys
- Master keys are never stored on the server; they are derived client-side or server-side during authentication
- Key metadata (key IDs, encryption algorithms) is stored separately from encrypted keys

### Password Change with Key Re-encryption

- **Automatic Re-encryption** – When a user changes their password, all VaultSpace keys are automatically re-encrypted with the new master key before updating the password
- **Password Verification** – The system verifies that the current password can decrypt at least one VaultSpace key before proceeding with password change
- **Data Integrity** – The re-encryption process ensures that all VaultSpace keys are properly encrypted with the new master key, maintaining the hierarchical key structure
- **Zero Downtime** – Password change and key re-encryption happen seamlessly without interrupting file access or service availability

**Note**: This feature is available in the unreleased version and will be included in future releases.

## PostgreSQL Security

### Database Security

- **Connection Security** – PostgreSQL connections use authentication and can be configured with SSL/TLS
- **Parameterized Queries** – All database queries use parameterized queries to prevent SQL injection
- **ORM Usage** – SQLAlchemy ORM provides additional protection against SQL injection attacks
- **Access Controls** – Database user permissions are restricted to necessary operations
- **Schema Management** – Database schema is automatically created using SQLAlchemy ORM, ensuring consistent structure

## Configuration Security

### Environment Variables

- Required secrets (`VAULT_SECRET_KEY`, `JWT_SECRET_KEY`, `POSTGRES_PASSWORD`, `DOCKER_PROXY_TOKEN`) are validated at startup
- Missing or malformed values prevent the orchestrator from launching
- Sensitive values in the CLI config viewer can be hidden/shown with the password visibility toggle
- PostgreSQL connection credentials are required for v2.0.0 deployments

### Log File Management

- Application logs are written to a dedicated directory (`ORCHESTRATOR_LOG_DIR`)
- Log directories are created at startup with configurable permissions
- Structured logs exclude sensitive payloads and user-supplied content

## Operational Considerations

- **Session cookies** default to `Secure`, but HTTP-only deployments must explicitly set `VAULT_SESSION_COOKIE_SECURE=false`. Ensure proxies terminate HTTPS before disabling this protection
- **JWT tokens** must be securely stored client-side and refreshed before expiration
- **PostgreSQL** requires PostgreSQL 16 for production deployments. Ensure proper backup strategies for both encrypted file volumes and PostgreSQL database
- **VaultSpace keys** are encrypted with user master keys, so losing a master key means losing access to all VaultSpaces owned by that user
- **Password change** with automatic key re-encryption ensures all VaultSpace keys are re-encrypted with the new master key before updating the password
- **SSO providers** must be configured with valid callback URLs matching `VAULT_URL`. Host header validation prevents Host header injection attacks
- **Email Magic Link** requires SMTP configuration with TLS/SSL for secure email delivery. Magic link tokens are single-use and time-limited
- **Domain rules** map email domains to SSO providers, enabling domain-based authentication. Domain patterns should be validated to prevent injection attacks
- **Captcha and rate limiting** rely on in-memory stores and reset on process restart—consider Redis for horizontal scaling if running multiple orchestrator instances
- **Docker proxy interactions** trust upstream TLS termination—add mutual TLS or network-level ACLs when running outside a single Docker network
- **Logging** routes operational logs through structured file logging, with all entries sanitized to remove control characters before writing to disk, mitigating log-forging attacks
- **Cached state** in the Docker proxy is bounded by short TTLs to avoid leaking stale information while minimizing proxy traffic
- **File encryption** ensures that even if storage is compromised, file contents remain protected through client-side encryption
- **Database backups** should be performed regularly for PostgreSQL, including encrypted file volume backups

For additional security guidance, review the [Vault](Vault) documentation for E2EE details and [CI/CD](CI-CD) for deployment practices.

---

← [Previous](Architecture) | [Home](Home) | [Next](leyzenctl)
