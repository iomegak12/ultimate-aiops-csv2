# Prompt 01 — app/config.py & app/topology.py

**Goal:** the two foundation modules everything imports — settings/credential and the service graph,
**including the flag-gated `promo-service` edge** that seeds the whole incident.

**Before you run this:** `.env` exists (prompt 00). This is a **uv** project — add deps with `uv add`,
NOT `pip install`. Foundation deps:
`uv add python-dotenv azure-identity azure-monitor-query azure-monitor-opentelemetry-exporter`.

> **Layout note (read once).** The capstone is one package, `app/`. Foundation modules live at the
> package root (`app/config.py`, `app/topology.py`, `app/incident.py`); later phases add subpackages
> (`app/mcp`, `app/agents`, `app/ui`, `app/ml`). Create `app/__init__.py` (empty) so `app` is a package,
> and run everything from the **capstone root** as modules (e.g. `python -m app.mcp.serve_mcp`). Modules
> import each other as `from app import config, topology`.

---

### Paste into GitHub Copilot Chat

```
Create app/__init__.py (empty) and two flat, self-contained modules (no classes unless trivial).

app/config.py — load configuration from .env (python-dotenv; load the capstone-root .env if present
else search upward). Provide:
- MCP_HOST = "127.0.0.1"
- MCP_PORTS = {"telemetry":8101,"topology":8102,"deployments":8103,"ml":8104,
               "remediation":8105,"notify":8106}
- mcp_url(name) -> f"http://{MCP_HOST}:{MCP_PORTS[name]}/mcp"
- force_azure_routing() -> raise if OPENAI_API_KEY is set (we route to Azure OpenAI only).
- env getters (raise a clear error if missing): appinsights_connection_string(),
  appinsights_resource_id(); azure_openai_endpoint(); azure_openai_deployment() default "gpt-5.1";
  azure_openai_api_version() default to the latest GA/preview that supports gpt-5.1.
- get_credential() -> a cached azure.identity.DefaultAzureCredential (one shared credential for the
  chat client, the KQL client, the exporter, and the AML calls).
- side-store paths used later: TOPOLOGY_STORE=".topology.json", INCIDENT_STATE=".incident_state.json",
  DEPLOYS_STORE=".deploys.json", AUDIT_LOG=".audit.log", POLICY_FILE="app/configs/policy.yaml",
  BUSINESS_VALUE_MAP="app/configs/business_value_map.yaml".
- local ML model dirs (no Azure ML): LOG_MODEL_DIR="app/ml/log_embeddings/local_model",
  PEER_MODEL_DIR="app/ml/peer_pca/local_model".
- VOLUME_BAR = 5  (the edge-inference noise filter used by topology in phase 1).

app/topology.py — the e-commerce checkout graph, with promo-service present but flag-gated:
  frontend-web -> checkout-api -> {payment-service -> [payments-sql-db (SQL), payment-gateway (HTTP)],
                                   inventory-service -> inventory-sql-db (SQL)}
  PLUS a flag-gated edge: checkout-api -> promo-service (HTTP), promo-service is a "service" node.
Provide:
- NODES: dict name->kind where kind is "service" | "sql" | "external".
- DECLARED_EDGES: the canonical edges that EXCLUDE the promo edge (it is "new" until phase 1 confirms
  it) — i.e. the graph as documentation knew it before Black Friday.
- LIVE_EDGES: DECLARED_EDGES PLUS (checkout-api, promo-service, "HTTP") — the graph as it actually is
  once the flag is on (the incident generator emits calls on this edge).
- PROMO_EDGE = ("checkout-api", "promo-service", "HTTP").
- SERVICES = service nodes; DEPENDENCY_TARGETS = sql + external nodes.
- declared_graph() -> {"nodes":[...], "edges": DECLARED_EDGES, "services":[...]}  (seed for topology-mcp)
- get_topology() / walk_downstream(service) / walk_upstream(service) over LIVE_EDGES -> BFS list of
  {name,kind,depth,type,via}, nearest hop first; raise KeyError on unknown node.
Keep a short comment by PROMO_EDGE: "flag-activated 21:00; the seed of the whole incident."
```

---

### Quick check
`python -c "import app.topology as t; print(t.walk_downstream('checkout-api'))"` lists payment-service,
inventory-service, **promo-service**, then the SQL/external leaves. `t.declared_graph()` does **not**
contain the promo edge (it's "new" until Phase 1 confirms it).

➡️ Next: **`02_incident_generator.md`**.
