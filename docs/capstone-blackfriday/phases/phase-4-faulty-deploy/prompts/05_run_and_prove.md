# Prompt 05 — Run end-to-end & prove it reasons

**Goal:** the checkpoint and the proof. Attribute the regression to the 21:00 activation, then run the
`not_deploy` variant and show the agents *refuse to blame the activation* when the evidence doesn't
support it — the discipline that keeps attribution trustworthy.

---

### Run the phase (base incident)

```powershell
python -m app.incident --fault promo_regression --fast-forward   # once; wait ~1-2 min
python -m app.mcp.serve_mcp                                       # leave running
```
In `faulty_deploy_phase.ipynb`: orient → agents → workflow → (optional) UI. Expected: regression pinned
to **flash-deals-flag-on (9f3a1c)**; rollback recommended; `incident_state.get("faulty_deploy")` set.

### Prove it reasons (an innocent change)

```powershell
python -m app.incident --fault promo_regression --variant not_deploy --fast-forward
```
Wait ~1–2 min, re-run the workflow. Now the regression ramps gradually and is **not aligned** to the
21:00 activation; the Comparator's A/B shows no step at the activation, and the Attributer should say
**"not deploy-related — looks like gradual infra drift,"** declining to recommend a rollback. Same
agents, evidence-led restraint.

### Talk track
*"The valuable thing isn't that it can blame a deploy — it's that it WON'T when the timing doesn't line
up. That restraint is what makes the attribution worth acting on in the next phase."*

### Reset for the next phase
```powershell
python -m app.incident --fault promo_regression --fast-forward
```
Re-run so `incident_state.get("faulty_deploy")` carries the culprit change into Phase 6 (via Phase 5).

➡️ Next: **`../../phase-5-impact/`** — who's hurt, and how much?
