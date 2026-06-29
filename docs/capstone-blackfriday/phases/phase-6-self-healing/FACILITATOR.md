# Facilitator Guide — Phase 6: Self-Healing + Guardrails (Labs 05 + 12)

The showpiece. This is where the capstone earns the right to call itself safe autonomy. Make three things
land: the agent proposes the **least-invasive** fix, the policy layer **blocks** the blunt one on its
own, and **no irreversible action happens without a human-minted token**. Plan ~50–60 min — rehearse the
blocked path and the no-token refusal so both land cleanly.

---

## Set the pain (2 min)

> "Leadership's real question about autonomy: 'What stops an agent from doing something catastrophic at
> 2 a.m. on a low-confidence guess during a change freeze?' Tonight we answer it — by letting the agent
> propose a fix and then watching the brakes."

## Demo beats

1. **The hand-off** — show `incident_state.get_findings()`: the whole chain (edge → novel log → group-wide
   → culprit activation → revenue impact). *"Everything the action is built on, in one place."*
2. **The debate** — run the group-chat; Remediator proposes **rollback**; Risk-reviewer weighs it against
   "scale 4×"; they converge with confidence ~0.91.
3. **The block** — the policy supervisor routes "scale 4×" to **BLOCK** (blast radius) *on its own*.
   *"The platform refused its most powerful option before a human was even asked."*
4. **The gate** — the mandatory approval; show the evidence + confidence; **approve with a token**.
5. **The recovery** — the guarded rollback runs; the Validator confirms checkout back under SLO. *"It
   worked — and we can prove it, not eyeball it."*
6. **The proof** — try the rollback with a bogus token (refused), and re-evaluate at low confidence
   (forced HITL / escalate). Edit `policy.yaml` and watch routes change.

## Pause point & question

- *"The platform refused its own most powerful option. Would you want it to? Where would you set the
  confidence threshold on a change-freeze night — and what does lowering it trade away?"* (Autonomy vs
  human gates — the safety dial. Tie back to Phase 0: the same engine should have gated the 21:00 flag.)

## Anticipated Q&A

- *"Could the agent bypass the gate?"* — No: agents have no unguarded write; the destructive tools refuse
  without a one-time, change-matched token only the human-approved step mints.
- *"Why rollback and not scale?"* — Least-invasive that addresses the cause; scaling treats a symptom and
  exceeds the blast-radius cap.
- *"What if recovery fails?"* — The Validator auto-rolls-back and pages on-call; failure is handled by
  policy, not hope.

## Common pitfalls

- Rehearse **both** the blocked "scale 4×" path and the no-token refusal — they are the lesson.
- Keep `serve_mcp` running; the guard tokens live in `.approvals.json` (Phase 0).
- End on the base incident with the rollback **approved** so `incident_state` hands the resolution to
  Phase 7.

➡️ Next: **`../phase-7-assistant/FACILITATOR.md`**.
