# Telemetry

Leyzen Vault surfaces live rotation metrics, container states, and audit logs through the orchestrator dashboard. The telemetry service balances insight with operational safety by pruning caches and sanitizing user-supplied data before logging. Metrics track vault service container rotation and health status.

## Metrics Collection

- `RotationTelemetry` samples CPU, memory, and network deltas from rotated vault containers at the SSE interval (`ORCHESTRATOR_SSE_INTERVAL_MS`). Histories cover the last 60 seconds for metrics and five minutes for container state.
- Metrics are cached to avoid over-polling the Docker proxy. Cached snapshots power the dashboard landing page while live SSE events update charts.

```bash
# Stream raw SSE events for troubleshooting
curl -N -H "Cookie: session=<your-session-cookie>" http://localhost:8080/orchestrator/api/stream
```

## Container History

- The snapshot loop stores per-container state/health pairs with timestamps, enabling the dashboard's state wave visualization.
- Rotation counts, active vault container names, and ETAs are exposed through the SSE payload so operators can correlate events with HAProxy health checks.

## Logs and CSP Reports

- `/orchestrator/logs` renders the structured log file managed by `FileLogger`. Use `/orchestrator/logs/raw` to download the plain text for offline analysis.
- CSP violation intake rate limits per client IP and truncates oversized payloads, recording only document URI, directive, and blocked URI fields.

Review [Security Model](Security-Model) for details on CSP handling and [CI/CD](CI-CD) for tests that validate telemetry imports.

---

← [Previous](Vault) | [Home](Home) | [Next](CI-CD)
