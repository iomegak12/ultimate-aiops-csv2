# Phase 4 — Faulty Deployment Detection (Checkpoint #5 · Lab 08)

> Phase 3 said "the whole service regressed." This phase answers **what changed** — and pins it to the
> 21:00 flag activation via a change-aware A/B. No ML; statistical comparison + reasoning.

## What you'll build (added to `app/`)

- `app/agents/faulty_deploy/agents.py` — **Comparator → Attributer → Decision** (built in the notebook).
- `app/agents/faulty_deploy/workflow.py` — sequential; recommends a rollback but **defers the action gate
  to Phase 6** (the platform shouldn't ask twice); OTel; `incident_state` hand-off.
- `app/agents/faulty_deploy/deploy_memory.py` — remembers deploy→outcome history.
- `app/ui/faulty_deploy/` — the before/after A/B view split at the activation time.

## The story beat

Reads `incident_state.get("outlier")` (`group_wide: true` → a service-wide regression). The Comparator
runs a **change-aware pre/post A/B** split at the **21:00 activation** (from `deployments-mcp`); the
Attributer pins the regression to the Flash-Deals activation (`9f3a1c`); the Decision recommends rolling
back the activation. The finding (`culprit_change`, `recommend: rollback`) is handed to Phase 6, which
owns the actual gated action.

## Build sequence (prompts/)

| # | Prompt | Produces |
|---|--------|----------|
| 01 | `01_phase_signal.md` | orient; read the outlier hand-off; show the activation in `deployments-mcp` |
| 02 | `02_agents.md` | Comparator / Attributer / Decision — **in the notebook** |
| 03 | `03_workflow.md` | sequential A/B + attribution; recommend rollback; write `incident_state` |
| 04 | `04_ui_skin.md` | the before/after A/B view split at the activation |
| 05 | `05_run_and_prove.md` | run it; then the `not_deploy` variant proves it won't blame an innocent change |

## Checkpoint

The A/B shows a clear step at 21:00; the Attributer names the **`flash-deals-flag-on` activation
(9f3a1c)**; the Decision recommends rollback (not executed here);
`incident_state.get("faulty_deploy")` holds the culprit change for Phase 6.

See **`FACILITATOR.md`**.  ➡️ Next: **`../phase-5-impact/`**.
