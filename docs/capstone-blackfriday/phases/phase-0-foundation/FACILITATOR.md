# Facilitator Guide — Phase 0: Foundation

The least glamorous session and the most important one. Your job: get the class to a **shared, live
incident** and a substrate that responds, and to sell *why* one growing app beats seven separate demos.
Plan ~45–60 min (≈10 set-up story, ≈35 build, ≈10 discuss). The two ML models (phases 2 & 3) train
**locally in seconds** with scikit-learn — there are no endpoints to provision.

---

## The point of this session

> "We are not going to watch seven disconnected demos. We are going to cause **one** Black Friday
> incident and then, over the next sessions, add one capability at a time that reasons over the **same**
> incident — handing its findings to the next. By the end you'll have one application that plays the
> whole story end-to-end."

This is the mental model shift for experienced folks: the value is in the **hand-off** (`incident_state`),
not in any single agent.

## Demo beats (run-of-show)

1. **Set the pain** — tell the flag-flip story (21:00 flip → midnight saturation). Project the topology;
   point at the dashed `promo-service` edge: *"a service that wasn't on the map this morning."*
2. **Generate the incident** — run `python -m app.incident --fault promo_regression --fast-forward`;
   while it ingests (~1–2 min), explain the timeline it emits (healthy baseline → midnight surge).
3. **Show the substrate is live** — start `serve_mcp` (six clean lines), query telemetry to show the
   checkout SLO breach, open the console to show the **incident card** drawn from live telemetry.
4. **The proof** — run the `removed_edge` variant and re-query: the topology *changed*, proving the card
   isn't a fixture. Re-run the base fault to restore the new-edge story for next session.
5. **Hand off to build** — "Now you build the foundation. Same prompts in `prompts/`. From next session
   we add capabilities — we never rebuild this."

## Pause point & question

- *"Why does a shared incident matter more than seven separate demos?"* (Because real incidents don't
  arrive labeled by capability; the skill is making capabilities cooperate on one ambiguous signal — and
  that only shows when they share state.)

## Anticipated Q&A

- *"Why build the foundation as one package now?"* — Because phases extend it; rebuilding per phase (like
  the standalone labs) would break the hand-off that makes this one app.
- *"Why no agents yet?"* — Phase 0 is the stage, not the play. The first actor (topology) enters next.
- *"Can we reuse our earlier labs' Azure resources?"* — Yes; provisioning is reuse-first and idempotent.

## Common pitfalls (rehearse to avoid live)

- Generate the incident **once** per session; allow 1–3 min ingestion before querying.
- Assign yourself **`Cognitive Services OpenAI User`** on the OpenAI resource or the agents 401 later.
- Keep `serve_mcp` in its own terminal; restart it after editing any server file.
- Train the two local ML models **before** the phase-2 / phase-3 sessions (`train_local` — seconds; no Azure ML).
- Run everything from the capstone root as modules (`python -m app...`) so package imports resolve.

➡️ Next: **`../phase-1-topology/FACILITATOR.md`**.
