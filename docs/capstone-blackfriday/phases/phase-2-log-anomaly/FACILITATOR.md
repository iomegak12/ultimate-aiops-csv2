# Facilitator Guide — Phase 2: Log Anomaly Detection (Lab 07)

The first ML capability. Make the discrimination land: it doesn't match a known pattern — it measures
**distance from healthy** and tells a *meaningful* novelty from a harmless one. Plan ~45–60 min.
**Train the local model before class** (`02_train_local` — seconds with scikit-learn; no Azure ML).

---

## Set the pain (2 min)

> "Under sale load, logs explode with messages nobody wrote a rule for. You can't grep for an error you
> didn't anticipate. How do you catch the *new* failure mode in real time?"

## Demo beats

1. **The hand-off** — show `incident_state.get("topology")`: this phase starts from Phase 1's confirmed
   promo edge and looks *there*. *"Each capability stands on the last one's shoulders."*
2. **The reveal** — run agents+workflow; the Detector scores logs against the **local model** (via
   `ml-mcp`) and flags `promo.discount.timeout` as **novel** (~6× baseline) on promo calls; the Explainer says why.
3. **The gate** — label the cluster real (this also teaches the model). Show `incident_state` updated.
4. **The proof** — run the `benign_log` variant; a new-but-harmless template appears; the agents present
   it as low-signal and you label it benign; memory suppresses it. *"New ≠ bad. The model knows the
   difference."* Reset to base + label real before next session.

## Pause point & question

- *"No regex was written for this error — how did it know the pattern was new?"* (It embeds each line and
  measures distance from the healthy clusters; far = novel. That's why this earns a model where topology
  didn't.)

## Anticipated Q&A

- *"Why a model here but not in Phase 1?"* — Text needs featurization to measure similarity; topology was
  counting and graph reasoning.
- *"Does labeling change the model live?"* — It feeds `cluster_memory` (immediate suppression) and labels
  data for the next retrain (the MLOps story, Lab 13, beyond this capstone).

## Common pitfalls

- **Train the local model before class** (`02_train_local`). If the model dir is missing, `ml-mcp.score`
  returns a clear "model not trained yet" error rather than crashing — but you can't demo detection without it.
- Regenerate the base incident if you ran a variant last; allow ingestion lag before scoring.
- End on the base incident with the cluster labeled **real** so `incident_state` hands it to Phase 3.

➡️ Next: **`../phase-3-outlier/FACILITATOR.md`**.
