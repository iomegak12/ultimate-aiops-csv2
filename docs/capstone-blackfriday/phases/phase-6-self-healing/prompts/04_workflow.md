# Prompt 04 — Wire the workflow (group-chat → policy → mandatory HITL token → execute → validate)

**Goal:** the safety spine. Diagnose → debate (group-chat) → **policy routes the action** → **mandatory
human approval mints a one-time token** → guarded execute → validate (auto-rollback + page on failure) →
write `incident_state`. Built in a notebook cell (becomes `app/agents/self_healing/workflow.py`).

**Before you run this:** the agents (prompt 03) and policy supervisor (prompt 02) exist; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write notebook code orchestrating self-healing as a SEQUENTIAL spine
with a GROUP-CHAT decision node, the policy supervisor, a MANDATORY HITL token gate, a guarded executor,
and a validator — with OTel and the incident_state hand-off. Shared commons: from app.agents.common
import runtime, hitl, observability, incident_state. from app.agents.governance import policy_agent.

1. observability.span("self_healing.loop") wraps the run; ToolTrace lines for the UI.
2. run_heal(on_step) — async, open the MCP tools with AsyncExitStack:
   a. Diagnoser consolidates the chain (read incident_state.get_findings()).
   b. GROUP-CHAT: run Remediator and Risk-reviewer as a short proposer/challenger exchange; parse the
      agreed plan ```json {action, alternative_rejected, confidence}.
   c. POLICY ROUTING (the brakes) — call policy_agent.evaluate_action(action) AND
      evaluate_action(alternative_rejected). Show that the "scale 4x" alternative routes to "block"
      (blast radius). For the chosen rollback: if route=="block" -> stop; if "escalate" -> notify
      page_oncall and stop; if "auto_approve" -> proceed; if "require_approval" -> go to (d).
   d. MANDATORY HITL — Approver presents the plan + evidence + confidence; hitl.gate("Approve
      remediation", proposal=action, evidence=incident_state.get_findings(), confidence=action.
      confidence, flavour="pre_action"). On REJECT: stop, audit. On APPROVE: this is the ONLY place a
      token is minted.
   e. GUARDED EXECUTE — Executor mints the one-time token (deployments create_approval_token over the
      change_hash) and calls the guarded deployments request_rollback(service, change_ref, approval_token,
      change_hash). (For other action types it would use remediation restart/scale/drain — same guard.)
      NEVER act without a valid token.
   f. VALIDATE — Validator rechecks checkout-api SLO via telemetry (compare_windows / get_service_health).
      If recovered -> resolved. If NOT recovered -> auto-rollback the action and notify page_oncall.
   hitl.audit every decision + the PolicyDecision + the RemediationAction.
3. HAND-OFF — incident_state.record_finding("self_healing", {action, approved_by, recovered:bool,
   blocked_alternative:"scale 4x"}).
4. Run it: on_step prints "== <label> ==\n<text>"; result = await run_heal(on_step); reach the policy
   block (alternative) + the mandatory approval gate; approve; see recovery; print
   incident_state.get("self_healing").
```

---

### You should get
The debate proposes rollback; the policy layer **blocks** the "scale 4×" alternative; the mandatory gate
demands approval; on approve a one-time token is minted and the guarded rollback runs; the Validator
confirms checkout recovered; `incident_state.get("self_healing")` records it — ready for Phase 7.

➡️ Next: **`05_ui_skin.md`**.
