# Facilitator Guide — Phase 4: Faulty Deployment Detection (Lab 08)

Make two points land: (1) the "calendar check" a human does from memory is now a **verified causal
attribution**, and (2) **the activation, not the binary, is the release that matters.** No ML — pure
change-aware A/B + reasoning. Plan ~40–50 min.

---

## Set the pain (2 min)

> "Mid-incident, someone always says 'didn't we ship something last night?' Then ten minutes of arguing
> over the deploy calendar. The binary shipped weeks ago — but a flag flipped at 21:00. Which one broke
> us, and can you prove it?"

## Demo beats

1. **The hand-off** — show `incident_state.get("outlier")` group_wide=true → "a service changed; find
   what." This phase answers it.
2. **The reveal** — run agents+workflow; the Comparator's A/B shows a clean **step at 21:00**; the
   Attributer pins it to **flash-deals-flag-on (9f3a1c)**, distinguishing the weeks-old binary from the
   21:00 activation; the Decision recommends rollback.
3. **The restraint** — emphasize the recommendation is **gated in Phase 6**, not executed here. *"It
   diagnosed; it did not touch production."*
4. **The proof** — run `not_deploy`; no step at the activation; the agents decline to blame it. *"It
   won't cry 'deploy' when the timing doesn't fit."* Reset to base before next session.

## Pause point & question

- *"The binary shipped weeks ago — so why do we blame the 21:00 flag flip?"* (Because activation is the
  moment behaviour changed; A/B around the activation, not the binary, is what isolates cause. This is
  also why a change-freeze guardrail should gate *activations*, not just deploys — tie back to Phase 0.)

## Anticipated Q&A

- *"Why no ML?"* — A/B + significance + reasoning is enough; a model adds cost, not signal (an optional
  regression model is the advanced add-on in the standalone lab).
- *"Why not roll back right here?"* — One mandatory gate, in Phase 6, where guardrails also vet the
  action. Asking twice is bad UX and bad governance.

## Common pitfalls

- Regenerate the base incident if you ran `not_deploy` last.
- End on the base incident so the culprit change flows to Phase 5 → Phase 6.

➡️ Next: **`../phase-5-impact/FACILITATOR.md`**.
