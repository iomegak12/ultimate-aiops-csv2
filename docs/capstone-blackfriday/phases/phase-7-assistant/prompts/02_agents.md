# Prompt 02 — Build the assistant agents

**Goal:** **Router → Querier → Explainer → Summarizer** — route a plain-English question to the right
specialist, turn it into KQL, explain results, and draft the postmortem. Built in a notebook cell
(becomes `app/agents/assistant/agents.py`).

**Before you run this:** orient cell run; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write a notebook cell creating the assistant agents (a HANDOFF
team). Shared runtime: runtime.chat_client(); read-only tools runtime.mcp_tool("telemetry"),
runtime.mcp_tool("topology"), runtime.mcp_tool("deployments"), runtime.mcp_tool("notify"); ToolTrace per
agent; AsyncExitStack.

- Router (no tools) — classify a plain-English question and hand off to Querier (data question),
  Explainer (interpret a result), or Summarizer (write the postmortem).
- Querier (tools: telemetry) — turn the question into KQL, VALIDATE it (see prompt 03), SHOW the KQL to
  the user (transparency), run query_kql, return rows. (e.g. "show checkout 5xx by version since 21:00".)
- Explainer (tools: telemetry, topology, deployments) — interpret a result in plain SRE terms, citing the
  evidence.
- Summarizer (tools: notify) — draft the postmortem from incident_state.get_findings(): timeline (21:00
  activation -> midnight storm -> rollback -> recovery), root cause, business impact, action taken + who
  approved, and follow-ups (incl. a model-drift note pointing to Lab 13). Draft only — publishing is
  gated.

Keep it flat; one SRE-facing comment per agent.
```

---

### You should get
`router`, `querier`, `explainer`, `summarizer`. **Quick check:** `resp = await querier.run("show checkout
5xx by version since 21:00"); print(resp.text)` shows the generated KQL and the rows.

➡️ Next: **`03_kql_guardrails.md`**.
