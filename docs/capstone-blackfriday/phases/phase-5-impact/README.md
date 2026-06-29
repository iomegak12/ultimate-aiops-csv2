# Phase 5 — Business / User Impact Analysis (Checkpoint #6 · Lab 10)

> We know the cause. This phase answers **how much it matters** — turning a technical fault into
> dollars, users, and a fix-first priority. No ML; config (`business_value_map.yaml`) + reasoning.

## What you'll build (added to `app/`)

- `app/configs/business_value_map.yaml` — user journeys, revenue-bearing paths, per-transaction values.
- `app/agents/impact/agents.py` — **Impact-scorer → Prioritizer** (built in the notebook).
- `app/agents/impact/workflow.py` — concurrent scoring → sequential prioritize; **HITL on weight
  override**; OTel; `incident_state` hand-off.
- `app/agents/impact/impact_memory.py` — remembers weight overrides for consistency.
- `app/ui/impact/` — the ranked "fix-first" board with revenue-at-risk.

## The story beat

Reads `incident_state.get("faulty_deploy")` (the confirmed cause). It maps the checkout regression
through the topology to the **revenue-bearing checkout journey** and quantifies it (~18% of checkouts,
~$760K/hr, ~9,400 shoppers) using `business_value_map.yaml`. It also scores the concurrent **cosmetic
inventory glitch** and ranks it *below* checkout. The Prioritizer outputs a fix-first list; the finding
(`priority`, `revenue_at_risk`) is handed to Phase 6.

## Build sequence (prompts/)

| # | Prompt | Produces |
|---|--------|----------|
| 01 | `01_phase_signal.md` | orient; read the faulty-deploy hand-off; pull volume/users |
| 02 | `02_business_value_map.md` | `app/configs/business_value_map.yaml` (journeys, revenue paths, values) |
| 03 | `03_agents.md` | Impact-scorer / Prioritizer — **in the notebook** |
| 04 | `04_workflow.md` | concurrent score → prioritize → HITL weight override → write `incident_state` |
| 05 | `05_ui_skin.md` | the ranked fix-first board with $-at-risk |
| 06 | `06_run_and_prove.md` | run it; then **reweight** the value map to prove priority is config-driven |

## Checkpoint

Checkout is quantified and ranked **fix-first** above the cosmetic glitch; the weight-override gate works;
`incident_state.get("impact")` holds the priority + revenue-at-risk for Phase 6.

See **`FACILITATOR.md`**.  ➡️ Next: **`../phase-6-self-healing/`**.
