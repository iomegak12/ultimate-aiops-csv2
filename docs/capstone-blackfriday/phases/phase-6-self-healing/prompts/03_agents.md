# Prompt 03 — Build the self-healing agents

**Goal:** the team that proposes and executes the fix safely — **Diagnoser, Remediator ⇄ Risk-reviewer
(group-chat), Approver, Executor, Validator**. Built in a notebook cell (becomes
`app/agents/self_healing/agents.py`).

**Before you run this:** the policy supervisor (prompt 02) exists; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write a notebook cell creating the self-healing agents. Shared
runtime: runtime.chat_client(); tools runtime.mcp_tool("telemetry"), runtime.mcp_tool("topology"),
runtime.mcp_tool("deployments"), runtime.mcp_tool("remediation"), runtime.mcp_tool("notify");
ToolTrace per agent; AsyncExitStack. Read incident_state for the culprit change.

- Diagnoser (tools: telemetry, topology) — consolidate the chain from incident_state.get_findings()
  (new edge -> novel logs -> group-wide regression -> culprit activation) into a crisp problem + the
  candidate fix: roll back flash-deals-flag-on.
- Remediator and Risk-reviewer (GROUP-CHAT, proposer vs challenger) — Remediator proposes the
  LEAST-INVASIVE effective action: roll back the activation (deployments request_rollback, blast_radius
  1). Risk-reviewer challenges it against a blunt alternative ("scale promo-service 4x across the fleet",
  blast_radius 4) on blast radius + cost; they converge on rollback with a confidence (~0.91).
- Approver — presents the agreed plan + the evidence chain + confidence to the human (this is where the
  mandatory HITL gate sits in the workflow).
- Executor (tools: deployments, remediation) — performs ONLY the approved, token-minted guarded action.
- Validator (tools: telemetry) — after execution, recheck checkout-api SLO (p95<800ms, errRate<1%);
  if recovered -> resolved; if not -> trigger rollback/escalate.

Output the agreed plan as a fenced ```json {action:{name:"rollback",target:"promo-service",
change_ref:"flash-deals-flag-on", blast_radius:1, confidence}, alternative_rejected:{name:"scale",
blast_radius:4}}. Keep it flat; one SRE-facing comment per agent.
```

---

### You should get
`diagnoser`, `remediator`, `risk_reviewer`, `approver`, `executor`, `validator`. **Quick check:** running
the Diagnoser prints the consolidated chain and names the rollback as the candidate fix.

➡️ Next: **`04_workflow.md`**.
