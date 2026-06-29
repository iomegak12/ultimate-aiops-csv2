# Facilitator Guide — Phase 7: GenAI Ops Assistant + Postmortem (Lab 06)

The closer. Make two points land: the assistant has been the **human-facing thread** all along (it shows
its KQL, so nothing is a black box), and it **drafts the postmortem in minutes** — gated before publish.
Plan ~40–50 min.

---

## Set the pain (2 min)

> "The incident's resolved — and now everyone wants to go back to the sale. The postmortem gets written
> days later from memory, if at all. What if the system that watched the whole thing could draft it
> while the evidence is fresh — for a human to sign off?"

## Demo beats

1. **The whole story in one place** — show `incident_state.get_findings()`: six phases of findings the
   assistant will narrate.
2. **Ask it things** — type plain-English questions; show the **generated KQL** each time, then the
   answer. *"Transparency: it shows its work."*
3. **The postmortem** — draft from the full chain (timeline → cause → impact → action+approver →
   follow-ups, incl. the model-drift pointer to Lab 13). Review it; **approve to publish**.
4. **The proof** — ask a destructive/out-of-scope question; `validate_kql` refuses. *"The narrator is not
   a back door — still read-only, still guarded."*

## Pause point & question

- *"Should the 21:00 flag flip have been allowed at all? If the same guardrail had guarded the front
  door, does this incident even happen?"* (Ties the whole arc back to Phase 0 — governance at both ends.)

## Anticipated Q&A

- *"Is the postmortem trustworthy?"* — It's a **draft** built from cited findings + a human gate before
  publish; the assistant shows the KQL behind every claim.
- *"Why no ML?"* — Generative reasoning + retrieval over the findings; a trained model adds nothing here.
- *"What's the model-drift follow-up?"* — Black-Friday traffic likely drifted the anomaly/forecast models;
  that's Lab 13 (MLOps), the natural sequel beyond this capstone.

## Common pitfalls

- The console replaces the Phase 0 **stub** — make sure the shell's "/assistant" handler is the real one.
- Keep `serve_mcp` running so the assistant can actually query.

➡️ Next: **`../capstone-run/FACILITATOR.md`** — the full end-to-end run-of-show.
