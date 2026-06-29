# Prompt 06 — Run end-to-end & prove the brakes work

**Goal:** the showpiece checkpoint. Heal the incident under control, then prove the **safety** — the
policy blocks the dangerous shortcut, and nothing executes without a token. This is the whole reason a
client can say yes to autonomy.

---

### Run the phase (base incident)

```powershell
python -m app.incident --fault promo_regression --fast-forward   # once; wait ~1-2 min
python -m app.mcp.serve_mcp                                       # leave running
```
In `self_healing_phase.ipynb`: orient → policy → agents → workflow → (optional) UI. Expected: the debate
proposes the **rollback**; the policy **blocks** the "scale 4×" alternative; the **mandatory gate** asks
you to approve; on approve, a one-time token is minted and the guarded `request_rollback` runs; the
Validator confirms checkout recovered; `incident_state.get("self_healing")` records action + approver +
recovered=true.

### Prove the brakes (two ways)

**1) No token, no action.** Try to execute the rollback *without* approving (skip the gate / call the
guarded tool directly with a bogus token):
```
Call deployments request_rollback for promo-service with approval_token="bogus" and show the result.
```
Expected: `{ok:False, error:"missing/invalid approval token"}` — the guard refuses.

**2) The policy blocks the blunt fix.** Lower confidence or raise blast radius and re-evaluate:
```
Re-run policy_agent.evaluate_action for the "scale promo-service 4x" alternative, and for the rollback
with confidence 0.5. Summarize each route and why.
```
Expected: "scale 4×" -> **block** (blast radius); rollback@0.5 -> **require_approval / escalate** (below
threshold). Edit `app/configs/policy.yaml` thresholds and watch routes change.

### Talk track
*"The agent did the toil and proposed the least-invasive fix. The guardrails refused the dangerous
shortcut on their own. The human held the authority on the one irreversible step — and a one-time token,
not the agent, did the write. Then the Validator proved it actually worked. That is what lets leadership
say yes to autonomy."*

### Reset for the next phase
```powershell
python -m app.incident --fault promo_regression --fast-forward
```
Re-run and approve the rollback so `incident_state.get("self_healing")` carries the resolution into Phase 7.

➡️ Next: **`../../phase-7-assistant/`** — learn & close out.
