# Prompt 03 — Wire the workflow (sequential A/B → attribute → recommend → hand-off)

**Goal:** run Comparator → Attributer → Decision in sequence; recommend a rollback but **leave the action
to Phase 6**; write the culprit change to `incident_state`. Built in a notebook cell (becomes
`app/agents/faulty_deploy/workflow.py`).

**Before you run this:** the agents from prompt 02 exist; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write notebook code orchestrating the faulty-deploy agents as a
SEQUENTIAL compare->attribute->decide workflow with OTel, deploy memory, and the incident_state hand-off.
Shared commons: from app.agents.common import runtime, observability, incident_state, memory. Create
app/agents/faulty_deploy/deploy_memory.py: remember_outcome(change_ref, outcome, at), history().

1. observability.span("faulty_deploy.attribute") wraps the run; ToolTrace lines for the UI.
2. run_attribution(on_step) — async, open telemetry+deployments+notify tools, then sequentially
   comparator -> attributer -> decision (each fed the prior text); parse the Decision's ```json into a
   finding {culprit_change, recommend, metrics_delta}.
3. NO action here — this phase only RECOMMENDS. (The guarded rollback is owned by Phase 6, so the
   platform asks the human once, not twice.) Draft the Teams note via notify but execute nothing.
4. HAND-OFF — incident_state.record_finding("faulty_deploy", {culprit_change, recommend:"rollback",
   metrics_delta}). Phase 6 reads culprit_change to propose the exact rollback.
5. Run it: on_step prints "== <label> ==\n<text>"; finding = await run_attribution(on_step); print
   incident_state.get("faulty_deploy").
```

---

### You should get
The trace shows Comparator→Attributer→Decision; the regression is pinned to the **21:00 activation
(9f3a1c)**; a rollback is recommended (not executed); `incident_state.get("faulty_deploy")` holds the
culprit change — ready for Phase 6.

➡️ Next: **`04_ui_skin.md`**.
