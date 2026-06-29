# Prompt 02 — Build the three faulty-deploy agents

**Goal:** **Comparator → Attributer → Decision** — compare before/after the change, attribute the
regression, and recommend an action. Built in a notebook cell (becomes
`app/agents/faulty_deploy/agents.py`).

**Before you run this:** orient cell run; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write a notebook cell creating three faulty-deploy agents. Shared
runtime: runtime.chat_client(); read-only tools runtime.mcp_tool("telemetry"),
runtime.mcp_tool("deployments"), runtime.mcp_tool("notify"); ToolTrace per agent; AsyncExitStack.

- Comparator (tools: telemetry, deployments) — get the activation time from deployments
  (deployment_diff("promo-service")); run a CHANGE-AWARE A/B with telemetry compare_windows split at the
  21:00 activation (pre vs post): report checkout-api p95 / errRate and promo dependency p95 before vs
  after. State the deltas (e.g. p95 +480ms, errRate +4.1%).
- Attributer (tools: deployments) — correlate the regression to the change: recent_deployments for
  promo-service; pin it to the flash-deals-flag-on activation (build 9f3a1c). Distinguish "binary shipped
  weeks ago" from "ACTIVATION at 21:00 is the release that matters."
- Decision (tools: notify) — conclude: regression attributable to the 21:00 activation; recommend
  rolling it back (turn the flag off). Draft a Teams note (draft_teams) but DO NOT execute anything.
  Output a fenced ```json {culprit_change:{ref:"flash-deals-flag-on",version:"9f3a1c",at,type:
  "flag_activation"}, recommend:"rollback", metrics_delta:{p95,errRate}}.

Keep it flat; one SRE-facing comment per agent.
```

---

### You should get
`comparator`, `attributer`, `decision` agents. **Quick check:** `resp = await comparator.run("A/B the
checkout regression around the 21:00 activation."); print(resp.text)` shows a clear post-activation step.

➡️ Next: **`03_workflow.md`**.
