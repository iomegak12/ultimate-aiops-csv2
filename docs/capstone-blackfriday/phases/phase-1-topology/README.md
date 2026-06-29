# Phase 1 — Topology & Dependency Drift (Checkpoint #2 · Lab 09)

> The first capability enters. It reasons over the **same incident** Phase 0 generated, and it writes
> its finding to `incident_state` so Phase 2 can build on it.

## What you'll build (added to `app/`)

- `app/agents/topology/agents.py` — **Discovery → Verifier → Drift-detector** (built live in the notebook).
- `app/agents/topology/workflow.py` — sequential discover→verify→drift, **HITL on new edges**, then the
  **guarded** `update_topology` (mint a one-time token, then write). The agents never write; the human
  does, through the token.
- `app/agents/topology/graph_memory.py` — remembers confirmed/rejected edges.
- `app/ui/topology/` — the dependency-graph view with the drift diff (new edge dashed) + Confirm/Reject.

The MCP servers and `update_topology` already exist (Phase 0). This phase only adds the agents,
workflow, UI skin, and memory.

## The story beat

The agents infer the live graph from the last 24h of `dependencies` telemetry, verify it, and diff it
against the canonical map seeded in Phase 0. The diff surfaces a **new edge: `checkout-api →
promo-service`** — the flag-flip from 21:00. You **Confirm** it; a token is minted and the canonical map
is versioned forward. The finding (`new_edge`) is written to `incident_state` for the next phase.

## Build sequence (prompts/)

| # | Prompt | Produces |
|---|--------|----------|
| 01 | `01_phase_signal.md` | point at this phase's slice of the incident; read prior hand-off (empty here) |
| 02 | `02_agents.md` | the 3 topology agents — **in the notebook** |
| 03 | `03_workflow.md` | sequential workflow + HITL + guarded `update_topology` + OTel + write `incident_state` |
| 04 | `04_ui_skin.md` | the dependency-graph view + drift diff + Confirm/Reject |
| 05 | `05_run_and_prove.md` | run it; then inject a **removed** edge to prove it reasons |

## Checkpoint

Open `topology_phase.ipynb`, run the cells: the trace shows Discovery→Verifier→Drift-detector, the
Drift-detector flags `checkout-api → promo-service` as **new**, you hit **Confirm/Reject**, and Confirm
bumps the canonical graph to a new version. `incident_state.get("topology")` now holds the confirmed new
edge.

See **`FACILITATOR.md`** for the teaching script.

➡️ Next: **`../phase-2-log-anomaly/`**.
