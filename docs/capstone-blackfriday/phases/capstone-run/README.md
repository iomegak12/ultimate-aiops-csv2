# Capstone Run — the whole incident, end to end (★)

> Not a new capability — the **assembly**. Everything is built; now watch the seven capabilities play on
> one incident, in order, with a single mandatory human gate. This is the "complete working application"
> the course was building toward.

## What you'll build (added to `app/`)

- `app/capstone.py` — an orchestrator that runs the full chain on one fresh incident:
  `topology → log_anomaly → outlier → faulty_deploy → impact → self_healing → assistant`, threading
  `incident_state` between phases and pausing only at the **one mandatory** approval gate (plus the
  selective gates where you choose to stop).
- `capstone_full.ipynb` — the single notebook that runs it all and shows the growing `incident_state`.

No new agents or tools — this composes the phases you already built.

## The story beat

Generate the incident once, then run every phase's workflow in sequence. Each reads the prior findings
and writes its own; the only place execution touches production is the Phase 6 approval. At the end the
assistant drafts the postmortem and `incident_state` contains the entire chain — the whole Black Friday
night, reasoned end to end.

## Build sequence (prompts/)

| # | Prompt | Produces |
|---|--------|----------|
| 01 | `01_assemble.md` | `app/capstone.py` — the end-to-end orchestrator over the existing phase workflows |
| 02 | `02_run_full_incident.md` | run it on one incident; then swap the root cause to prove the whole chain adapts |

## Checkpoint (the definition of done for the whole capstone)

One command runs the incident from new-edge detection to postmortem; the chain stops only at the single
mandatory, token-gated rollback approval; `incident_state.get_findings()` shows all seven phases; the
console plays the full story. This satisfies the **combined validation checklist** in
[`CAPSTONE_blackfriday_promo_regression.md`](../../CAPSTONE_blackfriday_promo_regression.md) §13.

See **`FACILITATOR.md`** for the full run-of-show.
