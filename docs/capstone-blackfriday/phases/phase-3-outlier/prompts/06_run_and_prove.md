# Prompt 06 — Run end-to-end & prove it reasons

**Goal:** the checkpoint and the proof. On the base incident the agents correctly say "group-wide, not an
outlier" and take no action; then inject a **hot replica** and watch them flag a *true* peer outlier and
offer a targeted action — proving the distinction is real, not scripted.

---

### Run the phase (base incident)

```powershell
python -m app.incident --fault promo_regression --fast-forward   # once; wait ~1-2 min
python -m app.mcp.serve_mcp                                       # leave running
```
In `outlier_phase.ipynb`: orient → agents → workflow → (optional) UI. Expected: **group_wide=true**, no
drain/replace, `incident_state.get("outlier")` recorded.

### Prove it reasons (a true single outlier)

```powershell
python -m app.incident --fault promo_regression --variant hot_replica --fast-forward
```
Wait ~1–2 min, re-run the workflow. Now `promo-service-1` towers over its peers; the Verifier returns
**group_wide=false** and offers a **Drain/Replace** action behind the HITL gate. Same agents, opposite
verdict.

### Talk track
*"This phase changed nothing on the base incident — and that's the point. It ruled out 'one bad node,'
which turned 'some requests are slow' into 'the whole service regressed.' That narrowing is exactly what
sends us to the next question: who changed promo-service?"*

### Reset for the next phase
```powershell
python -m app.incident --fault promo_regression --fast-forward
```
Re-run so `incident_state.get("outlier")` carries **group_wide=true** into Phase 4.

➡️ Next: **`../../phase-4-faulty-deploy/`** — what changed at 21:00?
