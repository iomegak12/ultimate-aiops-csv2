# Prompt 03 — the six MCP servers (+ the shared guard-token mechanism)

**Goal:** the tools every agent acts through — **telemetry, topology 🔒, deployments 🔒, ml (local),
remediation 🔒, notify** — each a small **FastMCP** server over **Streamable HTTP**, sharing one
launcher, one structured envelope, and **one guard-token mechanism** so destructive tools refuse to act
without a human-minted, one-time approval token.

**Before you run this:** `app/config.py`, `app/topology.py`, `app/incident.py` (for `.deploys.json`),
and `uv add fastmcp`.

---

### Paste into GitHub Copilot Chat

```
Create app/mcp/ as a subpackage (app/mcp/__init__.py). Build six flat FastMCP servers using the
standalone fastmcp library (from fastmcp import FastMCP — NOT mcp.server.fastmcp), each runnable over
Streamable HTTP. Each: mcp = FastMCP(<name>); tools @mcp.tool() return the structured envelope dict
(see base_server); type optional args as `str | None = None` / `int | None = None`; end with
if __name__=="__main__": from app.mcp import base_server; base_server.run_quiet(mcp, "<key>").
Import shared bits with `from app import config, topology`.

app/mcp/base_server.py — shared infrastructure:
- run_quiet(mcp, name): mcp.run(transport="http", host=config.MCP_HOST, port=config.MCP_PORTS[name],
  path="/mcp", stateless_http=True, show_banner=False, log_level="warning",
  uvicorn_config={"access_log": False}); first set "asyncio" logger CRITICAL and
  "mcp","uvicorn","uvicorn.access","uvicorn.error","sse_starlette" to WARNING; print one line
  f"{name}-mcp -> {config.mcp_url(name)}" flush=True.
- ok(data, evidence_ref=None) -> {"ok":True,"data":data,"error":None,"evidence_ref":evidence_ref}
  and err(msg) -> {"ok":False,"data":None,"error":msg,"evidence_ref":None}. Every tool returns one.
- THE GUARD-TOKEN MECHANISM (shared by all guarded servers), persisted to ".approvals.json":
  * create_approval_token(change_hash) -> mint a random one-time token, store {token:{change_hash,
    used:False, at}}; return the token. (Called ONLY by a human-confirmed step, never given to agents.)
  * consume_token(approval_token, change_hash) -> return True only if the token exists, is unused, and
    its change_hash matches; then mark it used and persist. Otherwise False. Guarded tools MUST call
    this and do nothing on False.

telemetry_server.py (key "telemetry") — Application Insights via LogsQueryClient on the RESOURCE scope
(config.appinsights_resource_id(), config.get_credential()). Scope every query to topology.SERVICES /
topology.DEPENDENCY_TARGETS so agents never see framework self-observability spans. Tools:
- query_kql(kql, timespan_minutes=60)
- get_service_health(since_minutes=10, until_minutes=0): per cloud_RoleName p50/p95/errRate/cnt.
- get_dependency_latency(since_minutes=10, until_minutes=0): per target,type p95/cnt, slowest first.
- get_exceptions(since_minutes=10, until_minutes=0): per cloud_RoleName,type cnt.
- compare_windows(faulty_since=10, faulty_until=0, base_since=22, base_until=12): join service +
  dependency health across the two windows (the before/after view used by phases 1, 4, 6).
- list_services(lookback_hours=24) and infer_edges(lookback_hours=24, min_calls=None): edge inference
  for phase 1 (dependencies | summarize calls,p95 by caller=cloud_RoleName,target,type | where
  calls > min_calls or config.VOLUME_BAR).
- get_instance_metrics(service, since_minutes=15): per cloud_RoleInstance p50/p95/errRate/reqRate
  (phase 3 peer vectors).
- get_logs(service=None, since_minutes=10, kinds="exceptions,traces", limit=500): raw log lines for
  phase 2 embedding (return type/message/timestamp/operation_Id).

topology_server.py (key "topology") — the canonical, VERSIONED graph persisted to config.TOPOLOGY_STORE
(.topology.json); seed from topology.declared_graph() on first use (so the promo edge is initially
ABSENT). Tools: get_topology(), get_topology_history(), update_topology(changes, approval_token,
change_hash, note=None) [GUARDED via base_server.consume_token — add_edges/remove_edges/add_nodes, bump
version, append prior to history], revert_topology(version, approval_token, change_hash) [GUARDED].

deployments_server.py (key "deployments") — read config.DEPLOYS_STORE (.deploys.json). Tools:
- recent_deployments(within_minutes=1440, service=None): filter by age + service, newest first.
- deployment_diff(service): summarize what changed in the latest record (incl. flag_activation).
- request_rollback(service, change_ref, approval_token, change_hash) [GUARDED via consume_token] —
  record an intended rollback (and, for the demo, call app.incident.emit_recovery() so the Validator
  can confirm SLO recovery); return ok with the rollback record. Refuse without a valid token.

ml_server.py (key "ml") — scores against LOCAL scikit-learn models in-process (no Azure ML, no endpoint).
Tools: score(model, payload) and list_models(). `model` selects the local model dir — "log" ->
config.LOG_MODEL_DIR, "peer" -> config.PEER_MODEL_DIR. Lazy-load each model once with
mlflow.sklearn.load_model(<dir>) and read its JSON threshold sidecar; then apply the model-appropriate
scoring: for model="log" return per line {template, nearest_cluster, distance, is_novel} (distance vs the
novelty threshold); for model="peer" return per instance {instance, recon_error, is_outlier} (recon error
vs the threshold). list_models() returns the local model dirs that exist. Used by phases 2 and 3. (No-op
friendly: if a model dir is missing, return err("model not trained yet") so phase 0 still starts.)
Wrap each score in an OTel span ("ml.score") so scoring is observable in App Insights.

remediation_server.py (key "remediation") — restart(service, approval_token, change_hash),
scale(service, replicas, approval_token, change_hash), drain(node, approval_token, change_hash) — ALL
GUARDED via consume_token; refuse without a valid token. Enforce a blast-radius note (single service).
Used by phase 6.

notify_server.py (key "notify") — page_oncall(summary), create_ticket(title, body),
draft_teams(summary) — return drafts/records (no external calls). Used by phases 4, 6, 7.

app/mcp/serve_mcp.py — one launcher that starts all six servers together (each in its own thread or
subprocess), prints the six startup lines, and stays running until Ctrl+C. Runnable as
`python -m app.mcp.serve_mcp`.
```

---

### Quick check
`python -m app.mcp.topology_server` prints `topology-mcp -> http://127.0.0.1:8102/mcp` and seeds
`.topology.json` from the declared graph (no promo edge yet). Calling any guarded tool with
`approval_token="bogus"` returns `{ok:False, error:"missing/invalid approval token"}` — the guard
refuses without a real, unconsumed token.

➡️ Next: **`04_agents_common.md`**.
