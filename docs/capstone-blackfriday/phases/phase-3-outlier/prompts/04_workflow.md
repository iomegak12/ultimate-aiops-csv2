# Prompt 04 — Wire the workflow (sequential → action gate → hand-off)

**Goal:** run Outlier-finder → Verifier in sequence; **if** a true single outlier is found, gate a
drain/replace action via HITL (not taken in the base incident); write the finding to `incident_state`.
Built in a notebook cell (becomes `app/agents/outlier/workflow.py`).

**Before you run this:** the agents from prompt 03 exist; the local PCA model is trained; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write notebook code orchestrating the outlier agents as a SEQUENTIAL
find->verify workflow with a conditional HITL action gate, instance memory, OTel, and the incident_state
hand-off. Shared commons: from app.agents.common import runtime, hitl, observability, incident_state,
memory. Create app/agents/outlier/instance_memory.py: remember_bad_instance(instance, at), is_known_bad.

1. observability.span("outlier.detect") wraps the run; ToolTrace lines for the UI.
2. run_outlier(on_step) — async, open telemetry+ml tools, then sequentially finder -> verifier;
   parse the Verifier's ```json into a finding {group_wide, worst_instance, recon_errors}.
3. CONDITIONAL action gate — if finding.group_wide is False (a true peer outlier): hitl.gate("Peer
   outlier — drain/replace?", proposal={instance:worst_instance}, evidence={recon_errors},
   flavour="pre_action"); on approve, perform the guarded remediation drain via remediation-mcp (mint a
   token first — same guard pattern as topology); instance_memory.remember_bad_instance(...). If
   finding.group_wide is True (the base incident): take NO action — note "group-wide shift: a regression,
   not a peer outlier; handing to deploy attribution."
4. HAND-OFF — incident_state.record_finding("outlier", {group_wide, worst_instance, recon_errors}).
   Phase 4 reads group_wide=True as "service-wide regression -> investigate the change."
5. Run it: on_step prints "== <label> ==\n<text>"; finding = await run_outlier(on_step); print
   incident_state.get("outlier").
```

---

### You should get
On the base incident: the Verifier returns **group_wide=true**, no action is taken, and
`incident_state.get("outlier")` records it — the bridge to Phase 4.

➡️ Next: **`05_ui_skin.md`**.
