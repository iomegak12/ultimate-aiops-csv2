# Prompt 01 — Assemble the end-to-end orchestrator

**Goal:** `app/capstone.py` — one orchestrator that runs all seven phase workflows on a single incident,
threading `incident_state`, pausing only at the mandatory gate (and any selective gates you keep on).

**Before you run this:** Phases 0–7 built (all `app/agents/*/workflow.py` modules exist); `serve_mcp`
running.

---

### Paste into GitHub Copilot Chat

```
Create app/capstone.py — an async orchestrator that runs the full Black Friday incident end to end by
composing the EXISTING phase workflows (do not re-implement them). Import each phase's runner:
- from app.agents.topology.workflow import run_discovery
- from app.agents.log_anomaly.workflow import run_detection
- from app.agents.outlier.workflow import run_outlier
- from app.agents.faulty_deploy.workflow import run_attribution
- from app.agents.impact.workflow import run_impact
- from app.agents.self_healing.workflow import run_heal
- from app.agents.assistant.workflow import draft_postmortem
from app.agents.common import incident_state, observability

run_capstone(on_step, auto=False):
- wrap the whole run in observability.span("capstone.run").
- run the phases IN ORDER, each reading prior findings from incident_state and writing its own:
  topology -> log_anomaly -> outlier -> faulty_deploy -> impact -> self_healing -> postmortem.
- HITL behaviour: keep the Phase 6 approval as MANDATORY always. For the selective gates (topology
  confirm, log label, impact weights), respect an `auto` flag: if auto=True, auto-accept the expected
  path so the demo can run unattended; if auto=False, stop at each for the operator. The Phase 6 gate is
  NEVER auto-approved.
- after each phase, on_step(phase_name, short_summary) and print the growing incident_state.get_findings().
- return incident_state.get_findings() at the end.

Add a CLI: `python -m app.capstone [--auto]` that generates nothing (assumes the incident is already
emitted) and runs run_capstone with a console on_step printer.
```

---

### Quick check
`python -c "import app.capstone"` imports cleanly (all phase workflows resolve).

➡️ Next: **`02_run_full_incident.md`**.
