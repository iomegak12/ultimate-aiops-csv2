# Phase 7 — GenAI Ops Assistant + Postmortem (Checkpoint #8 · Lab 06)

> The cross-cutting narrator, completed. It has been the human-facing console all along (stubbed in Phase
> 0); now it answers plain-English questions over the whole incident and **drafts the postmortem** — with
> a pre-publish human gate and KQL guardrails.

## What you'll build (added to `app/`)

- `app/agents/assistant/agents.py` — **Router → Querier → Explainer → Summarizer** (built in the notebook).
- `app/agents/assistant/kql_guardrails.py` — validate generated KQL (allow-listed tables, time bounds,
  row caps; no destructive queries).
- `app/agents/assistant/workflow.py` — NL→KQL→explain across phases; **postmortem draft** with
  **pre-publish HITL**; OTel; reads the whole `incident_state`.
- `app/ui/assistant/` — completes the shell's "Ask the assistant" console + the postmortem review/publish.

## The story beat

Reads the entire `incident_state` (every phase's finding). Operators ask plain-English questions — the
assistant turns them into **validated KQL it shows them**, explains the results, and finally drafts the
**postmortem** (timeline, cause, impact, action + approver, follow-ups). A human reviews before publish
(`notify-mcp`). A forward pointer notes the model-drift follow-up (Lab 13, beyond this capstone).

## Build sequence (prompts/)

| # | Prompt | Produces |
|---|--------|----------|
| 01 | `01_phase_signal.md` | orient; read the whole `incident_state` (the full chain) |
| 02 | `02_agents.md` | Router / Querier / Explainer / Summarizer — **in the notebook** |
| 03 | `03_kql_guardrails.md` | KQL validation (allow-list tables, time bounds, row caps, no destructive) |
| 04 | `04_workflow.md` | NL→KQL→explain + postmortem draft + pre-publish HITL + write `incident_state` |
| 05 | `05_ui_console.md` | complete the assistant console + postmortem review/publish |
| 06 | `06_run_and_prove.md` | run it; then a destructive/out-of-scope query to prove the KQL guardrail refuses |

## Checkpoint

The assistant answers a plain-English question with **visible, validated KQL**, drafts a postmortem from
the full `incident_state`, and gates publish behind a human; `incident_state.get("assistant")` holds the
approved postmortem.

See **`FACILITATOR.md`**.  ➡️ Next: **`../capstone-run/`** — the whole incident, end to end.
