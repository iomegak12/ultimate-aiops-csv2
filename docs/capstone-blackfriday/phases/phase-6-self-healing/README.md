# Phase 6 — Closed-Loop Self-Healing + Guardrails (Checkpoint #7 · Labs 05 + 12)

> The safety centerpiece. Diagnosis is done; now — and only now — the platform proposes to touch
> production, behind every brake the series teaches: a debate, a policy layer that can **block**, a
> **mandatory token-gated** human approval, and a validator that auto-rolls-back.

## What you'll build (added to `app/`)

- `app/configs/policy.yaml` — confidence threshold, blast-radius cap, action allow-list, change-freeze.
- `app/agents/governance/policy_agent.py` — the **Policy/Guardrail supervisor** (Lab 12): routes every
  proposed action to **auto-approve / require-approval / block / escalate**.
- `app/agents/self_healing/agents.py` — **Diagnoser, Remediator ⇄ Risk-reviewer (group-chat), Approver,
  Executor, Validator** (Lab 05) — built in the notebook.
- `app/agents/self_healing/workflow.py` — sequential spine + group-chat decision + **policy supervisor**
  + **mandatory HITL token** + conditional executor + validator (auto-rollback + page on failure); OTel;
  `incident_state` hand-off.
- `app/ui/self_healing/` + `app/ui/governance/` — the proposed-plan/approve view + the policy decision
  console.

The remediation and deployments MCP servers (with their guard tokens) already exist from **Phase 0** —
this phase governs and uses them; it does not rebuild them.

## The story beat

Reads `incident_state.get("faulty_deploy")` (the culprit change) and `get("impact")` (why it's urgent).
The Diagnoser consolidates the chain; Remediator ⇄ Risk-reviewer debate and converge on **rolling back
the Flash-Deals activation** (least-invasive). The Policy supervisor **blocks** the tempting "scale promo
4×" alternative (blast radius), routes the rollback to **require-approval**; the human **approves with a
token**; the Executor performs the guarded `request_rollback`; the Validator confirms SLO recovery (or
auto-rolls-back + pages). The finding (`action`, `approved_by`, `recovered`) is handed to Phase 7.

## Build sequence (prompts/)

| # | Prompt | Produces |
|---|--------|----------|
| 01 | `01_phase_signal.md` | orient; read the faulty-deploy + impact hand-offs |
| 02 | `02_policy_and_guardrails.md` | `app/configs/policy.yaml` + the Policy/Guardrail supervisor (Lab 12) |
| 03 | `03_agents.md` | Diagnoser / Remediator ⇄ Risk-reviewer / Approver / Executor / Validator |
| 04 | `04_workflow.md` | group-chat + policy routing + mandatory HITL token + executor + validator + write `incident_state` |
| 05 | `05_ui_skin.md` | proposed-plan/approve view + the policy decision console |
| 06 | `06_run_and_prove.md` | run it; then prove the brakes: blocked "scale 4×", and no-token refusal |

## Checkpoint

The debate proposes rollback; the policy layer **blocks** the risky alternative; **no action runs without
a valid token**; on approval the guarded rollback executes and the Validator confirms recovery;
`incident_state.get("self_healing")` records the action + approver + recovery.

See **`FACILITATOR.md`**.  ➡️ Next: **`../phase-7-assistant/`**.
