# Prompt 03 — Build the three log-anomaly agents

**Goal:** **Parser → Detector → Explainer** — pull raw logs, score them for novelty, and explain the
finding in SRE terms. Built in a notebook cell (becomes `app/agents/log_anomaly/agents.py`).

**Before you run this:** the local model is trained (prompt 02); `serve_mcp` running; agent deps installed.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write a notebook cell creating three log-anomaly agents. Use the
shared runtime: runtime.chat_client(); read-only tools runtime.mcp_tool("telemetry") and
runtime.mcp_tool("ml"); attach runtime.ToolTrace(name) per agent. Enter MCP tools with
contextlib.AsyncExitStack.

- Parser (tools: telemetry) — pull the faulty-window logs via get_logs(service="promo-service",
  since_minutes=10, kinds="exceptions,traces"); normalize each line to a template (strip ids/numbers);
  return the deduped templates with counts.
- Detector (tools: ml) — call ml score(model="log", payload=<templates>); return the clusters flagged
  is_novel=True with their rate vs the healthy baseline. For this incident the promo.discount.timeout
  template is novel and ~6x baseline.
- Explainer (tools: telemetry) — for the novel cluster, fetch a couple of example traces (operation_Id)
  and explain in plain SRE terms: what the pattern is, that it's absent from the healthy baseline, and
  that it concentrates on promo-service calls. Output a fenced ```json {novel_cluster:{template,
  rate_vs_baseline,example_op_ids}, summary}.

Keep it flat; one SRE-facing comment per agent.
```

---

### You should get
`parser`, `detector`, `explainer` agents. **Quick check:** `resp = await detector.run("Score the recent
promo-service logs for novelty."); print(resp.text)` flags the `promo.discount.timeout` cluster as novel.

➡️ Next: **`04_workflow.md`**.
