# Prompt 01 — Point at the signal (read the whole story)

**Goal:** orient on the complete incident — every phase's finding — which the assistant will narrate and
summarize.

**Before you run this:** Phases 1–6 done on the base incident; `incident_state` holds the full chain;
`serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
In assistant_phase.ipynb, write a first orient cell:
- from app import config; from app.agents.common import incident_state, runtime, observability
- print incident_state.get_findings() — the whole story: topology(new edge) -> log_anomaly(novel) ->
  outlier(group_wide) -> faulty_deploy(culprit) -> impact(revenue_at_risk) -> self_healing(action,
  approved_by, recovered). This is what the assistant will answer questions about and summarize.
- comment the phase contract: "Phase 7 reads ALL findings; it writes incident_state.record_finding(
  'assistant', {postmortem, published:bool}) after a pre-publish human gate."
```

---

### Quick check
The cell prints the full accumulated chain across all six prior phases — the raw material for the
postmortem.

➡️ Next: **`02_agents.md`**.
