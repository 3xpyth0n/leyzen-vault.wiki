# Security Model

Leyzen Vault layers multiple defenses to protect the orchestrator, rotation control plane, and plugin workloads. The defaults assume HAProxy terminates TLS in front of the stack, but every component exposes overrides so hardened environments can tune policies.

## Perimeter and Transport Controls
- Flask is wrapped by Werkzeug’s `ProxyFix` with a configurable hop count so only trusted forwarding headers are honored.
- Session cookies are marked `HttpOnly`, `SameSite=Lax`, and `Secure` (unless `VAULT_SESSION_COOKIE_SECURE=false`), while the secret key is required at startup.
- The orchestrator injects strict CSP, Referrer Policy, X-Frame-Options, and Report-To headers on every response. Reports stream to `/orchestrator/csp-violation-report-endpoint`, which enforces payload size and per-IP rate limits.

```bash
# Verify HAProxy is presenting security headers
curl -I http://localhost:8080/orchestrator | grep -E 'Content-Security-Policy|Report-To'
```

## Authentication & Human Verification
- Credentials come from `.env`; passwords are hashed with Werkzeug and stored only in memory.
- Login forms issue single-use CSRF tokens with configurable TTLs. Captcha answers are stored server-side, with PNG or SVG rendering options.
- Failed attempts trigger IP-scoped rate limiting with a five-minute backoff window before allowing more guesses.

## Docker Control Plane Guardrails
- `docker-proxy` enforces bearer-token authentication, restricts endpoints to inspect/start/stop/wait/unpause, and filters container names against an allowlist derived from `VAULT_WEB_CONTAINERS`.
- The orchestrator wraps the proxy with `DockerProxyService`, caching inspect payloads for short intervals and logging every control action with the originating client IP.

## Rotation and Telemetry Safety
- `RotationService` ensures only one replica remains active, waits for healthy status before promoting new containers, and pauses rotation if the Docker proxy is unavailable.
- `RotationTelemetry` snapshots CPU, memory, and network rates, pruning histories to bounded windows to avoid unbounded growth or stale data.

## Reporting & Monitoring
- CSP violation intake trims reports to the essential fields and logs metadata without storing attacker-supplied payloads verbatim.
- Dashboard control endpoints validate state transitions so `kill` operations cannot run while rotation is active, and `rotate` requires an active loop.

Review [Plugins](Plugins) for additional guardrails when extending the runtime and [CI/CD](CI-CD) for automated validation steps.

---
← [Previous](Architecture) | [Home](Home) | [Next](leyzenctl)
