# Prompt 04 — Wire the workflow (concurrent score → prioritize → HITL → hand-off)

**Goal:** score the incidents **concurrently**, prioritize them **sequentially**, allow a human to
**override the weights**, and write the ranking to `incident_state`. Built in a notebook cell (becomes
`app/agents/impact/workflow.py`).

**Before you run this:** the agents from prompt 03 exist; value map present; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write notebook code orchestrating the impact agents as CONCURRENT
scoring -> SEQUENTIAL prioritize, with a HITL weight-override gate, OTel, impact memory, and the
incident_state hand-off. Shared commons: from app.agents.common import runtime, hitl, observability,
incident_state, memory. Create app/agents/impact/impact_memory.py: remember_override(journey, weight,
at), overrides().

1. observability.span("impact.analyze") wraps the run; ToolTrace lines for the UI.
2. run_impact(on_step) — async, open telemetry+topology tools. Identify the active incidents (checkout
   regression + cosmetic inventory glitch). Score them CONCURRENTLY (asyncio.gather over impact_scorer
   runs). Then run the Prioritizer on the collected scores; parse its ```json into {ranked, top}.
3. HITL weight override — present the ranking + the value-map weights; hitl.gate("Adjust business
   weights?", proposal=ranking, evidence={weights}, flavour="selective"). If the operator overrides a
   journey weight, impact_memory.remember_override(...) and RE-RUN the Prioritizer with the new weight;
   hitl.audit(...).
4. HAND-OFF — incident_state.record_finding("impact", {ranked, top:"checkout", revenue_at_risk}). Phase 6
   uses this to justify acting now.
5. Run it: on_step prints "== <label> ==\n<text>"; result = await run_impact(on_step); print
   incident_state.get("impact").
```

---

### You should get
Two incidents scored concurrently, checkout ranked **fix-first** with ~$760K/hr at risk, a weight-override
gate, and `incident_state.get("impact")` populated — ready for Phase 6.

➡️ Next: **`05_ui_skin.md`**.
