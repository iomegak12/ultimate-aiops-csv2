# Facilitator Guide — Phase 3: Peer-Group Outlier Detection (Lab 14)

The counter-intuitive checkpoint: it takes **no action** on the base incident and is still essential.
Make the lesson land — *ruling things out is reasoning too*, and "group-wide ≠ peer outlier." Plan
~40–50 min. **Train the local PCA model before class** (`02_train_local` — seconds; no Azure ML).

---

## Set the pain (2 min)

> "Averages lie. Eight promo replicas behind a load balancer; the service average looks merely bad. Is
> it one noisy neighbour we can drain in seconds, or is the whole service sick? The answer changes what
> you do next."

## Demo beats

1. **The hand-off** — show `incident_state.get("log_anomaly")`; this phase asks the next question: one
   node or all of them?
2. **The reveal** — run agents+workflow; the grid shows every promo replica elevated *together*; the
   Verifier returns **group_wide=true** → "a regression, not an outlier" → **no action**.
3. **The bridge** — *"So it's not a node to drain — it's a service that changed. That hands us straight
   to: who changed promo-service?"* Show `incident_state.get("outlier")`.
4. **The proof** — run `hot_replica`; one bar towers; the Verifier flips to **group_wide=false** and
   offers a guarded **Drain**. *"Same model, opposite call — because the shape of the data is different."*
   Reset to base before next session.

## Pause point & question

- *"This phase changed nothing. Why is it still worth a checkpoint?"* (It eliminates a cheaper hypothesis
  and converts a vague symptom into a precise one — narrowing the search before the expensive attribution
  step. Cheap ruling-out before costly digging is good triage.)

## Anticipated Q&A

- *"Why doesn't a group-wide shift trip the outlier model?"* — PCA flags distance from the *peer*
  subspace; if all peers move together they stay close to each other — low reconstruction error. That's
  the designed behaviour, and exactly the signal we want here.
- *"When WOULD it act?"* — the `hot_replica` case: one true outlier → a guarded drain/replace.

## Common pitfalls

- **Train the local PCA model before class** (`02_train_local`).
- Regenerate the base incident if you ran `hot_replica` last, or the group-wide story won't show.
- End on the base incident so `incident_state.get("outlier")` hands **group_wide=true** to Phase 4.

➡️ Next: **`../phase-4-faulty-deploy/FACILITATOR.md`**.
