# FAQ

Quick answers to recurring questions when operating Leyzen Vault.

## Why does `leyzenctl` fail with "docker: command not found"?

Ensure Docker Desktop or Engine is installed and available in `$PATH`. The CLI shells out to `docker compose`; verify the plugin works:

```bash
docker compose version
```

## How do I use the interactive TUI dashboard?

Simply run `./leyzenctl` without any arguments. The dashboard will launch automatically. If you need headless mode for automation or CI, use the `--no-ui` flag:

```bash
./leyzenctl --no-ui start
```

## HAProxy returns 503 after rotation. What should I check?

Confirm the active plugin exposes healthy replicas. Run `./leyzenctl status` to inspect containers and review `haproxy/haproxy.cfg` for correct backend names. If necessary, restart the stack:

```bash
./leyzenctl restart
```

## How do I configure the environment?

You have two options:

1. **Interactive wizard** (recommended): `./leyzenctl config wizard`
2. **Manual editing**: Edit `.env` directly, then run `./leyzenctl build` to regenerate artifacts

The wizard automatically initializes from `env.template` if your `.env` file is empty.

## How do I add or update an environment variable?

For standard variables, use:
```bash
./leyzenctl config set KEY VALUE
```

This validates input and regenerates configuration artifacts. For custom keys, edit `.env` directly and rerun `./leyzenctl build`.

## The dashboard stays on the login screen even with correct credentials.

Check that `VAULT_SESSION_COOKIE_SECURE` matches your environment. When running over plain HTTP, set it to `false` so browsers accept the session cookie. Also ensure time synchronization for CSRF token expiry.

## Can I disable rotation temporarily?

Yes. From the orchestrator dashboard, issue the `stop` control action, or use the TUI dashboard (`./leyzenctl`) to access rotation controls. You can also call the API directly:

```bash
curl -X POST -H "Authorization: Bearer <token>" \
     -H "Content-Type: application/json" \
     -b "session=<cookie>" \
     -d '{"action":"stop"}' \
     http://localhost:8080/orchestrator/api/control
```

## How do I view logs in the TUI?

Press `l` in the interactive dashboard to switch to the logs view. Logs stream in real-time and can be filtered to remove control characters.

## The wizard doesn't show all my environment variables.

The wizard dynamically loads variables from your `.env` file. If some variables aren't appearing, ensure they're properly formatted in `.env` (one `KEY=VALUE` per line). The wizard supports all variables—navigate through them using arrow keys.

## How do I switch between different environment files?

Use the `--env-file` flag:

```bash
./leyzenctl --env-file .env.production start
```

This applies to all commands and ensures the selected environment file is used for both configuration and Docker Compose generation.

## Still have questions?

Capture logs from `/orchestrator/logs` (or use the TUI logs view) and consult the [Developer Guide](Developer-Guide) before filing an issue. For security-related questions, see the [Security Model](Security-Model) documentation.

---
← [Previous](Developer-Guide) | [Home](Home) | [Next](Home)
