# Prompt 05 — Skin the UI (proposed plan + policy decision console)

**Goal:** extend the console with the two views that make the safety story visible — the proposed-plan /
approve panel (debate summary, evidence, confidence, Approve/Reject) and the policy decision console
(route + reason per action, with the blocked alternative shown) — mounted via `register_phase`.

**Before you run this:** the workflow from prompt 04 runs; `app/ui/shell` exists.

---

### Paste into GitHub Copilot Chat

```
Create app/ui/self_healing/ and app/ui/governance/ as APIRouters mounted via the shell's register_phase
hook (do NOT edit the shell). Import the self_healing workflow, policy_agent, and incident_state.

self_healing view:
- GET "/self-healing" -> render templates/self_healing.html: the proposed plan (rollback), the group-chat
  debate summary, the evidence chain (from incident_state.get_findings()), the confidence, and
  Approve/Reject buttons. On Approve -> drive the same token-mint + guarded execute + validate path as the
  notebook; show live recovery status (or auto-rollback + page on failure).

governance view:
- GET "/governance" -> render templates/governance.html: a live decision console listing each evaluated
  action with route (auto-approve/require-approval/BLOCK/escalate) + reason + confidence + blast radius.
  The "scale promo 4x" alternative shows as BLOCKED. Include a small 7-day PolicyDecision summary
  (counts by route) from the audit.

Both stream agent trace lines to the shell's /stream SSE panel. Show incident_state.get("self_healing")
as the hand-off to Phase 7.
templates/*.html — simple vanilla JS; no build step.
```

---

### Quick check
Visiting `/governance` shows the rollback as **require-approval** and "scale 4×" as **BLOCKED** with the
blast-radius reason; `/self-healing` shows the plan + Approve/Reject, and Approve drives the guarded
rollback to a recovered state.

➡️ Next: **`06_run_and_prove.md`**.
