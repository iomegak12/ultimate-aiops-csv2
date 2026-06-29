# Prompt 02 — Build the three topology agents

**Goal:** the agent team — **Discovery → Verifier → Drift-detector** — that infers the live graph,
filters noise, and diffs against the canonical map. Built in a notebook cell (becomes
`app/agents/topology/agents.py`).

**Before you run this:** `config.py`/`topology.py` exist; the six MCP servers are running
(`python -m app.mcp.serve_mcp`); `az login` done; agent deps installed (Phase 0 prompt 04).

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write a notebook cell that creates three topology agents for the
checkout platform. Use the shared runtime: from app.agents.common import runtime; build the client with
runtime.chat_client(); build read-only MCP tools with runtime.mcp_tool("telemetry") and
runtime.mcp_tool("topology") (approval_mode="never_require" — the agents must NOT get write access).
Attach runtime.ToolTrace(name) middleware per agent so every MCP call is visible.

The MCP tools are async context managers — enter them with contextlib.AsyncExitStack before building the
agents. Agents run with: response = await agent.run(message); text = response.text.

Three agents (from agent_framework import Agent):
- Discovery (tools: telemetry) — infer the live dependency graph: call infer_edges(lookback_hours=24);
  return the edges (caller -> target, type, calls, p95), weighting by call volume/recency. Do not judge
  drift yet.
- Verifier (tools: telemetry, topology) — drop one-offs/noise below the volume bar, then reconcile the
  inferred edges against get_topology() (the canonical graph). Output the set of CONFIRMED real edges.
- Drift-detector (tools: topology) — diff the confirmed edges against get_topology(); output a fenced
  ```json block {new_edges:[{caller,target,type,calls}], removed_edges:[...], changed:[...]}. For this
  incident it should flag checkout-api -> promo-service as a NEW edge.

Keep it flat and readable; one short SRE-facing comment per agent.
```

---

### You should get
`discovery`, `verifier`, `drift_detector` agents bound to gpt-5.1 and the read-only telemetry/topology
tools. **Quick check:** `resp = await drift_detector.run("Diff the live graph against canonical.");
print(resp.text)` shows a JSON diff with `checkout-api → promo-service` under `new_edges`.

➡️ Next: **`03_workflow.md`** wires them sequentially with the HITL gate and the guarded write.
