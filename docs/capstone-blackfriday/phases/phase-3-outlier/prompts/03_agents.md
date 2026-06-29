# Prompt 03 — Build the two outlier agents

**Goal:** **Outlier-finder → Verifier** — score per-instance vectors and decide whether it's one bad
node or a group-wide shift. Built in a notebook cell (becomes `app/agents/outlier/agents.py`).

**Before you run this:** the local PCA model is trained (prompt 02); `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write a notebook cell creating two outlier agents. Shared runtime:
runtime.chat_client(); read-only tools runtime.mcp_tool("telemetry") and runtime.mcp_tool("ml");
ToolTrace per agent; AsyncExitStack for the tools. Two agents (right-sized — a bigger team adds nothing):

- Outlier-finder (tools: telemetry, ml) — get_instance_metrics("promo-service", since_minutes=15)
  for the per-instance vectors; ml score(model="peer", payload=<vectors>); return per instance
  {instance, recon_error, is_outlier}, worst first.
- Verifier (tools: telemetry) — apply the decisive check: is ONE instance diverging from healthy peers,
  or is the WHOLE group shifting together (all elevated, none far from the others)? Rule out
  newly-started/draining instances. Output a fenced ```json {group_wide:bool, worst_instance,
  recon_errors, verdict} — group_wide=True means "service issue, not a peer outlier; look at what
  CHANGED" (bridge to Phase 4); group_wide=False means a true peer outlier (drain/replace candidate).

Keep it flat; one SRE-facing comment per agent.
```

---

### You should get
`outlier_finder`, `verifier` agents. **Quick check:** `resp = await verifier.run("Is promo-service one
bad node or a group-wide shift?"); print(resp.text)` returns `group_wide:true` on the base incident.

➡️ Next: **`04_workflow.md`**.
