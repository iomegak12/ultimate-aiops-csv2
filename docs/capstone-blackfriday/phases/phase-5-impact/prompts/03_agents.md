# Prompt 03 — Build the impact agents

**Goal:** **Impact-scorer (one per incident) → Prioritizer** — quantify each incident's business impact
and rank them. Built in a notebook cell (becomes `app/agents/impact/agents.py`).

**Before you run this:** the value map exists (prompt 02); `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write a notebook cell creating impact agents. Shared runtime:
runtime.chat_client(); read-only tools runtime.mcp_tool("telemetry"), runtime.mcp_tool("topology");
ToolTrace per agent; AsyncExitStack. Load app/configs/business_value_map.yaml.

- Impact-scorer (tools: telemetry, topology) — for ONE incident: walk topology to map the affected
  service to its user journey; pull affected-transaction rate + affected users from telemetry; compute
  revenue_at_risk = affected_txn_rate x value_per_txn x weight (from the value map). Return
  {incident, journey, users, affected_pct, revenue_at_risk}. (Run one scorer per incident — checkout and
  the cosmetic inventory glitch — concurrently.)
- Prioritizer (no tools) — given the per-incident scores, produce a fix-first RANKING by business
  impact (not technical severity). Output a fenced ```json {ranked:[{incident,score,users,
  revenue_at_risk}], top}. checkout should rank above the cosmetic inventory glitch.

Keep it flat; one SRE-facing comment per agent.
```

---

### You should get
`impact_scorer` (run per incident) and `prioritizer`. **Quick check:** scoring checkout returns a large
`revenue_at_risk` (~$760K/hr) vs a near-zero value for the cosmetic inventory glitch.

➡️ Next: **`04_workflow.md`**.
