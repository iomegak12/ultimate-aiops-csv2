# Prompt 02 — policy.yaml & the Policy/Guardrail supervisor (Lab 12)

**Goal:** the safety layer that makes autonomy acceptable — a policy file plus a supervisor agent that
routes every proposed action to **auto-approve / require-approval / block / escalate**, and writes an
audit. This is the meta-capability the whole capstone leans on.

**Before you run this:** `uv add pyyaml`; the remediation/deployments MCP guards exist (Phase 0).

---

### Paste into GitHub Copilot Chat

```
Create app/configs/policy.yaml and app/agents/governance/policy_agent.py. Import from app: config and
agents.common (hitl, memory, observability).

app/configs/policy.yaml — confidence_threshold: 0.7; blast_radius_max: 1 (entities); action_allow_list:
[restart, scale, drain, rollback]; change_freeze: {enabled: false, windows: []}; rate_limit_per_hour: 5;
approval_routing: {approver: "on-call-sre", timeout_seconds: 300, on_timeout: "escalate"}. Comment each
so a facilitator can edit live.

app/agents/governance/policy_agent.py — a Policy/Guardrail supervisor (formalizes agents.common.
guardrails). evaluate_action(action) where action = {name, target, blast_radius, confidence, scale_to?}:
- if name not in action_allow_list -> "block"
- elif blast_radius > blast_radius_max -> "block"   (this is what stops "scale promo 4x across fleet")
- elif change_freeze active for now -> "escalate"
- elif confidence < confidence_threshold -> "require_approval"  (force a human)
- elif low-risk + high-confidence + single entity -> "auto_approve"
- else -> "require_approval"
Return {route, reason}. ALWAYS write a PolicyDecision audit entry (hitl.audit / a customEvent-style
record) with route, reason, confidence, blast_radius, and wrap evaluation in observability.span(
"policy.evaluate"). The supervisor never executes — it only routes; execution stays behind the
remediation/deployments guard tokens.
```

---

### Quick check
`evaluate_action({"name":"scale","target":"promo-service","blast_radius":4,"confidence":0.9})` returns
`{"route":"block", ...}`; `evaluate_action({"name":"rollback","target":"promo-service","blast_radius":1,
"confidence":0.91})` returns `{"route":"require_approval", ...}`.

➡️ Next: **`03_agents.md`**.
