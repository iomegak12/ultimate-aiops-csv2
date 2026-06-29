# Prompt 01 — Point at the signal (and read the hand-offs)

**Goal:** orient on the full diagnosis the prior phases produced — the cause and why it's urgent — which
together justify proposing an action.

**Before you run this:** Phases 4 and 5 done on the base incident (`faulty_deploy` and `impact` findings
present); `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
In self_healing_phase.ipynb, write a first orient cell:
- from app import config; from app.agents.common import incident_state, runtime, observability, guardrails
- print incident_state.get_findings() — the whole chain so far: topology(new edge) -> log_anomaly(novel)
  -> outlier(group_wide) -> faulty_deploy(culprit_change=flash-deals-flag-on 9f3a1c) -> impact(top=
  checkout, revenue_at_risk). This is the evidence the action will be built on.
- print guardrails.read_policy() — the brakes that will govern the action.
- comment the phase contract: "Phase 6 reads faulty_deploy.culprit_change to propose the rollback and
  impact to justify urgency; it writes incident_state.record_finding('self_healing', {action,
  approved_by, recovered:bool})."
```

---

### Quick check
The cell prints the accumulated chain (all prior findings) and the policy thresholds — everything the
remediation will cite and be governed by.

➡️ Next: **`02_policy_and_guardrails.md`**.
