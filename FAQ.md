# FAQ

Quick answers to recurring questions when operating Leyzen Vault.

## Why does `leyzenctl` fail with "docker: command not found"?
Ensure Docker Desktop or Engine is installed and available in `$PATH`. The CLI shells out to `docker compose`; verify the plugin works:

```bash
docker compose version
```

## HAProxy returns 503 after rotation. What should I check?
Confirm the active plugin exposes healthy replicas. Run `./leyzenctl status` to inspect containers and review `haproxy/haproxy.cfg` for correct backend names. If necessary, restart the stack:

```bash
./leyzenctl restart
```

## How do I add a new environment variable?
Use `./leyzenctl config set KEY VALUE` so input is validated and saved to `.env`. If the key is custom, edit `.env` directly and rerun `./leyzenctl build` to regenerate artifacts.

## The dashboard stays on the login screen even with correct credentials.
Check that `VAULT_SESSION_COOKIE_SECURE` matches your environment. When running over plain HTTP, set it to `false` so browsers accept the session cookie. Also ensure time synchronization for CSRF token expiry.

## Can I disable rotation temporarily?
Yes. From the dashboard, issue the `stop` control action or call the API directly:

```bash
curl -X POST -H "Authorization: Bearer <token>" \
     -H "Content-Type: application/json" \
     -b "session=<cookie>" \
     -d '{"action":"stop"}' \
     http://localhost:8080/orchestrator/api/control
```

Still blocked? Capture logs from `/orchestrator/logs` and consult the [Developer Guide](Developer-Guide) before filing an issue.

---
← [Previous](Developer-Guide) | [Home](Home) | [Next](Home)
