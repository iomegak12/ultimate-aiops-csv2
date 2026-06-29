# Prompt 02 — Run the full incident & prove the whole chain reasons

**Goal:** the grand finale. Run the entire incident end to end on one fresh generation, then **swap the
root cause** and watch every phase adapt — proving the whole application reasons, not just one agent.

---

### Run the whole story

```powershell
python -m app.incident --fault promo_regression --fast-forward   # once; wait ~1-2 min
python -m app.mcp.serve_mcp                                       # leave running
python -m app.capstone --auto                                    # or run capstone_full.ipynb
```
Expected end-to-end: `09` flags the new promo edge → `07` finds the novel cluster → `14` says "group-wide,
not a node" → `08` pins the 21:00 activation → `10` ranks checkout fix-first (~$760K/hr) → `05+12`
**block the blunt fix, you approve the rollback with a token, checkout recovers** → `06` drafts the
postmortem. `incident_state.get_findings()` holds all seven phases. (Drop `--auto` to stop at each
selective gate; the Phase 6 approval is always mandatory.)

### Prove the whole chain reasons (swap the root cause)

```powershell
python -m app.incident --fault promo_regression --variant not_deploy --fast-forward
python -m app.capstone --auto
```
Now the regression isn't tied to the activation: `08` declines to blame the deploy, and the downstream
recommendation/action changes accordingly — the *entire pipeline* followed the evidence, not a script.
Try `--variant hot_replica` too and watch `14` flip to a true peer outlier with a different remediation.

### Talk track
*"Seven capabilities, one incident, one human decision. We didn't wire seven demos together — we built an
application that reasons across the whole incident, hands findings phase to phase, and keeps a human on
the only step that touches production. Change the incident and it adapts. That's the reference
implementation you can point at your own platform."*

### Definition of done
Walk the **combined validation checklist** in
[`CAPSTONE_blackfriday_promo_regression.md`](../../../CAPSTONE_blackfriday_promo_regression.md) §13 — every box green on one run.
