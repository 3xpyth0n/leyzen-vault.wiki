# Security Model

Leyzen Vault implements a defense-in-depth security architecture to protect the orchestrator, rotation control plane, and plugin workloads. The system assumes HAProxy terminates TLS in front of the stack, but every component exposes configuration overrides for hardened environments.

## Security Philosophy

The platform assumes adversaries actively probe static infrastructure. Leyzen Vault responds by:

1. **Rotating container identities** – Minimizing the window for persistent exploitation
2. **Regenerating configuration artifacts** – Every lifecycle command rebuilds Compose and HAProxy configs
3. **Minimizing attack surfaces** – Strict allowlists, privilege separation, and authenticated control planes
4. **Enforcing multiple security layers** – No single point of failure in the security model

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

- Administrator credentials come from `.env` file (`VAULT_USER`, `VAULT_PASS`)
- Passwords are hashed using Werkzeug's security functions and stored only in memory
- Plaintext passwords are never persisted or logged

### CSRF Protection

- Login forms issue single-use CSRF tokens with configurable time-to-live (TTL)
- Tokens are required for captcha refreshes and login POST requests
- Tokens are retired immediately after successful use

### Human Verification (Captcha)

- Captcha challenges are generated server-side with PNG (Pillow) or hardened SVG fallback rendering
- Captcha solutions are cached server-side and invalidated after verification
- Repeated failures trigger IP-scoped rate limiting with a five-minute backoff window

### Rate Limiting

Failed login attempts are tracked per client IP address. After exceeding the threshold, subsequent attempts are blocked for five minutes to prevent automated credential guessing.

## Docker Control Plane Guardrails

### Docker Proxy Authentication

The `docker-proxy` service enforces strict access controls:

- **Bearer token authentication** – All requests must include a valid `DOCKER_PROXY_TOKEN`
- **Endpoint allowlist** – Only `inspect`, `start`, `stop`, `wait`, and `unpause` operations are permitted
- **Container name filtering** – Container names must match an allowlist derived from `VAULT_WEB_CONTAINERS`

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

## Configuration Security

### Environment Variables

- Required secrets (`VAULT_SECRET_KEY`, `VAULT_PASS`, `DOCKER_PROXY_TOKEN`) are validated at startup
- Missing or malformed values prevent the orchestrator from launching
- Sensitive values in the CLI config viewer can be hidden/shown with the password visibility toggle

### Log File Management

- Application logs are written to a dedicated directory (`ORCHESTRATOR_LOG_DIR`)
- Log directories are created at startup with configurable permissions
- Structured logs exclude sensitive payloads and user-supplied content

## Operational Considerations

- **Session cookies** default to `Secure`, but HTTP-only deployments must explicitly set `VAULT_SESSION_COOKIE_SECURE=false`. Ensure proxies terminate HTTPS before disabling this protection
- **Captcha and rate limiting** rely on in-memory stores and reset on process restart—consider Redis for horizontal scaling if running multiple orchestrator instances
- **Docker proxy interactions** trust upstream TLS termination—add mutual TLS or network-level ACLs when running outside a single Docker network
- **Logging** routes operational logs through structured file logging, with all entries sanitized to remove control characters before writing to disk, mitigating log-forging attacks
- **Cached state** in the Docker proxy is bounded by short TTLs to avoid leaking stale information while minimizing proxy traffic

For additional security guidance when extending the platform, review [Plugins](Plugins) and [CI/CD](CI-CD) documentation.

---

← [Previous](Architecture) | [Home](Home) | [Next](leyzenctl)
