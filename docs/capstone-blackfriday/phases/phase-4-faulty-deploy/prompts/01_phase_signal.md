# Prompt 01 — Point at the signal (and read the hand-off)

**Goal:** orient on the change timeline, and read Phase 3's "group-wide regression" verdict.

**Before you run this:** Phase 3 ended on the base incident with `incident_state.get("outlier")`
group_wide=true; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
In faulty_deploy_phase.ipynb, write a first orient cell:
- from app import config; from app.agents.common import incident_state, runtime, observability
- print incident_state.get("outlier") — group_wide=true says "service regressed; find what changed."
- via deployments-mcp recent_deployments(within_minutes=1440, service="promo-service") and
  deployment_diff("promo-service"), print the change history — note the dark-launch build 9f3a1c and the
  21:00 flag_activation "flash-deals-flag-on".
- comment the phase contract: "Phase 4 writes incident_state.record_finding('faulty_deploy',
  {culprit_change:{ref,version,at,type}, recommend:'rollback', metrics_delta}). The ACTION is gated in
  Phase 6, not here."
```

---

### Quick check
The cell prints group_wide=true and the `flash-deals-flag-on` activation at 21:00 (build 9f3a1c) in the
deployment history.

➡️ Next: **`02_agents.md`**.
