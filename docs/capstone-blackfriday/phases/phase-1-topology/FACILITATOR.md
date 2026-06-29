# Facilitator Guide — Phase 1: Topology & Dependency Drift (Lab 09)

The first capability. Make two things land: (1) the map maintains itself from live telemetry, and (2)
the **guard** — the agents diagnose, but only a human + a one-time token can change canonical state.
This guard is the pattern every later destructive action reuses. Plan ~45–60 min.

---

## Set the pain (2 min)

> "RCA, impact, self-healing — every diagnosis assumes you know what calls what. But the only diagram is
> a Visio from two years ago, and last night someone flipped on a new service. If the map is wrong,
> every downstream answer is wrong."

## Demo beats (run-of-show)

1. **The gap** — run the orient cell: the inferred edges include `checkout-api → promo-service`, the
   declared graph doesn't. *"The map doesn't know about last night."*
2. **The reveal** — run the agents + workflow; narrate the trace: Discovery infers → Verifier filters
   noise → Drift-detector flags the **new edge**. Show it streaming in the console.
3. **The gate** — hit Confirm/Reject. Confirm: a token is minted, `update_topology` bumps the version.
   Show `get_topology()` before/after. *"The agent proposed; you authorized; a one-time token did the
   write."*
4. **The hand-off** — show `incident_state.get("topology")`: the confirmed edge is now the baseline the
   next phase builds on.
5. **The proof** — run the `removed_edge` variant; the drift-detector flags a disappearance instead.
   *"Same agents, different evidence."* Reset to base + Confirm before next session.

## Pause point & question

- *"It flagged the new edge but didn't auto-add it. Why is a human in this specific loop?"* (A wrong
  auto-added edge poisons every downstream diagnosis — RCA, impact, healing. The cost of a bad write is
  high and irreversible-ish, so it earns a gate; read-only discovery does not.)

## Anticipated Q&A

- *"Why not let the agent write the map directly?"* — The guarantee is structural: agents have no write
  tools; the canonical map changes only via a human-minted, one-time, change-matched token.
- *"How is this 'live'?"* — It's inferred from `dependencies` telemetry every run; the `removed_edge`
  proof shows it tracks reality.
- *"Does confirming once mean it's trusted forever?"* — `graph_memory` remembers decisions; a rejected
  edge stays dismissed until reality changes.

## Common pitfalls

- If you ran a variant at the end of Phase 0, **regenerate the base incident** before this phase or the
  new-edge story won't be present.
- Keep `serve_mcp` running; restart after editing `agents.py`/`workflow.py`.
- End the session on the **base incident with the promo edge Confirmed**, so `incident_state` hands the
  new edge to Phase 2.

➡️ Next: **`../phase-2-log-anomaly/FACILITATOR.md`**.
