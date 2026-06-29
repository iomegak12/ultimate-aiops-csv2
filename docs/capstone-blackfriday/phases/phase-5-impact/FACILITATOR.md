# Facilitator Guide — Phase 5: Business / User Impact Analysis (Lab 10)

Make the distinction land: **severity is technical; priority is business.** Two problems are firing; the
agent ranks by dollars and users, not by which alarm is loudest — and the business owns the weights. No
ML by design. Plan ~40–50 min.

---

## Set the pain (2 min)

> "It's Black Friday and two things are broken at once: checkout is failing, and product images are
> glitching. You can't fix both first. Which one, and how do you defend the choice to the VP on the
> bridge?"

## Demo beats

1. **The hand-off** — show `incident_state.get("faulty_deploy")`: we know the cause; now, how much does
   it matter?
2. **The reveal** — run the value map + agents + workflow; the Impact-scorer prices checkout at
   ~$760K/hr and ~9,400 users; the cosmetic glitch near zero; the Prioritizer ranks checkout **fix-first**.
3. **The gate** — the weight-override gate: a human can adjust business judgment; overrides are remembered.
4. **The proof** — edit the value map (drop checkout's weight or raise inventory's value) and re-run; the
   ranking reorders. *"It priced what you told it to value."* Restore weights.

## Pause point & question

- *"Two incidents are firing. Which do you fix first — and is that a technical or a business call?"*
  (Business. Severity is a property of the signal; priority is a property of value-at-risk. The value map
  makes that explicit and auditable.)

## Anticipated Q&A

- *"Why no ML?"* — Mapping signals to business value is configuration + reasoning; a trained model would
  obscure a decision leadership wants to see and control.
- *"Where do the dollar figures come from?"* — `business_value_map.yaml` (value per transaction × affected
  rate × weight) — illustrative; you tune it to the client's real numbers.

## Common pitfalls

- The "prove it reasons" step here is **config**, not a generator variant — edit the YAML and restore it.
- Ensure `incident_state.get("impact")` shows checkout on top before Phase 6 (it justifies acting now).

➡️ Next: **`../phase-6-self-healing/FACILITATOR.md`**.
