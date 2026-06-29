# Facilitator Guide — Capstone Run (the full incident, end to end)

The payoff session. Everything is built; now you run the whole Black Friday night in one go and let the
class feel the cooperation. Plan ~30–40 min (≈15 run, ≈10 the proof, ≈10 wrap-up + the §13 checklist).

---

## Set it up (2 min)

> "Over the last sessions we built seven capabilities on one incident. Tonight we press play and watch
> them work together — predict, detect, diagnose, prioritize, heal, learn — with a human on exactly one
> decision."

## Demo beats (run-of-show)

1. **Generate once** — `python -m app.incident --fault promo_regression --fast-forward`; wait for ingestion.
2. **Press play** — `python -m app.capstone --auto` (or `capstone_full.ipynb`). Narrate the chain as it
   streams: new edge → novel log → group-wide → 21:00 activation → $760K/hr fix-first → **block the blunt
   fix → you approve the rollback → recovery** → postmortem. Show `incident_state` growing after each phase.
3. **The one decision** — stop and point at the single mandatory gate: *"Six read-only diagnoses, one
   human-authorized action. That ratio is the whole safety story."*
4. **The proof** — re-run with `--variant not_deploy` (08 declines to blame the deploy and the chain
   adapts) and `--variant hot_replica` (14 flips to a true peer outlier). *"Change the incident; the whole
   application re-reasons."*
5. **Close on §13** — walk the combined validation checklist in the case study; tick every box live.

## Pause point & question

- *"Where did each capability earn its place — and where did a phase add value by taking *no* action?"*
  (Outlier ruled out a cheaper hypothesis; faulty-deploy refused to over-claim; the human gate sat on the
  only irreversible step. Cooperation + restraint, not seven independent heroes.)

## Wrap-up talking points

- The value was the **hand-off** (`incident_state`), not any single agent.
- Two capabilities used ML (07 text, 14 PCA); five used reasoning + tools — judgment about *when* to use a
  model is part of the lesson.
- The same policy engine should guard the **front door** (the 21:00 flag flip — Phase 0) and the **back
  door** (the rollback — Phase 6). Governance at both ends.
- Sequel: model drift under abnormal traffic → **Lab 13 (MLOps)**, beyond this capstone.

## Common pitfalls

- Run within ~10 min of generating; keep `serve_mcp` up; ML endpoints (phases 2–3) provisioned.
- `--auto` auto-accepts the *selective* gates for an unattended run; the **Phase 6 approval is never
  auto-approved** — approve it live.
