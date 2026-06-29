# Prompt 04 — Wire the workflow (sequential → HITL label → hand-off)

**Goal:** run Parser → Detector → Explainer in sequence, surface the novel cluster to a human to
**label** (real vs benign), remember the label, and **write the finding to `incident_state`**. Built in a
notebook cell (becomes `app/agents/log_anomaly/workflow.py`).

**Before you run this:** the agents from prompt 03 exist; the local model is trained; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write notebook code orchestrating the log-anomaly agents as a
SEQUENTIAL parser->detector->explainer workflow with a HITL labeling gate, cluster memory, OTel, and the
incident_state hand-off. Shared commons: from app.agents.common import runtime, hitl, observability,
incident_state, memory. Create app/agents/log_anomaly/cluster_memory.py (memory.read_json/write_json):
is_benign(template) and remember_cluster(template, label, at).

1. observability.span("log_anomaly.detect") wraps the run; ToolTrace lines collected for the UI.
2. run_detection(on_step) — async, open telemetry+ml tools with AsyncExitStack, then sequentially
   parser -> detector -> explainer (each fed the prior text); parse the Explainer's ```json into a
   finding dict.
3. HITL + memory — for the novel cluster: if cluster_memory.is_benign(template) -> auto-suppress (note
   it). Else hitl.gate("Novel log cluster", proposal=finding.novel_cluster, evidence={rate_vs_baseline,
   example_op_ids}, flavour="selective") -> label real|benign; cluster_memory.remember_cluster(template,
   label, now); hitl.audit(...).
4. HAND-OFF — if labeled real: incident_state.record_finding("log_anomaly", {novel_cluster:{...},
   labeled:"real"}). (If benign: record labeled:"benign" so later phases know it was dismissed.)
5. Run it: on_step prints "== <label> ==\n<text>"; finding = await run_detection(on_step); reach the
   label gate; print incident_state.get("log_anomaly").
```

---

### You should get
The trace shows Parser→Detector→Explainer, the novel `promo.discount.timeout` cluster is surfaced, you
label it real, and `incident_state.get("log_anomaly")` holds it — ready for Phase 3.

➡️ Next: **`05_ui_skin.md`**.
