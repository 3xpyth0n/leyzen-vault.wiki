# Plugins

Leyzen Vault discovers service plugins from Python packages under `vault_plugins/`. Each plugin encapsulates Compose fragments, rotation metadata, and HAProxy health-check settings so the orchestrator can treat workloads as interchangeable modules.

## Directory Layout

```
vault_plugins/
  filebrowser/
    __init__.py
    plugin.py
  paperless/
    __init__.py
    plugin.py
```

Create a new package with the same structure. The orchestrator auto-imports `<plugin>/plugin.py` when the `VAULT_SERVICE` slug matches `VaultServicePlugin.name`.

## Implementing `VaultServicePlugin`

```python
from vault_plugins import VaultServicePlugin

class ExamplePlugin(VaultServicePlugin):
    name = "example"
    replicas = 2
    min_replicas = 1
    web_port = 8080
    healthcheck_path = "/healthz"
    dependencies = ("example-db",)

    def build_compose(self, env):
        self.setup(env)
        return {
            "services": {
                "example-web": {
                    "image": "example/app:latest",
                    "depends_on": list(self.dependencies),
                    "networks": ["vault-net"],
                }
            }
        }
```

Key hooks:

- `setup(env)` – Resolve overrides from `.env` (`VAULT_WEB_REPLICAS`, `VAULT_WEB_PORT`, health-check path/host).
- `build_compose(env)` – Return Compose fragments merged with the base stack.
- `get_containers()` – Override if container names do not follow the `<name>_webN` convention.

## Operational Tips

- Declare supporting services (databases, caches) in `dependencies` so they start before the web workload.
- Attach workloads to `vault-net` for HAProxy access and `control-net` when the orchestrator must reach them.
- Store plugin secrets in `.env` and read them during `setup(env)`—never hard-code credentials.
- Document plugin-specific environment variables in the [Quickstart](Quickstart) or page dedicated to your extension.

Test new plugins with `./leyzenctl build` followed by `./leyzenctl start`. The orchestrator logs rotation progress and health-check results in the dashboard’s logs view.

---

← [Previous](leyzenctl) | [Home](Home) | [Next](Telemetry)
