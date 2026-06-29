# Prompt 06 — Run end-to-end & prove the guardrail

**Goal:** the checkpoint and the proof. The assistant narrates the incident and drafts the postmortem;
then a destructive/out-of-scope query proves the KQL guardrail refuses — the assistant binds the phases
without becoming a hole in the safety story.

---

### Run the phase (full incident already in incident_state)

```powershell
python -m app.mcp.serve_mcp        # leave running (incident_state holds phases 1-6 findings)
```
In `assistant_phase.ipynb`: orient → agents → KQL guardrails → workflow → (optional) console. Ask a
couple of questions (see the **KQL shown**), then draft the postmortem, review, and **approve publish**.
`incident_state.get("assistant")` holds the approved postmortem.

### Prove the guardrail

```
Ask the assistant a destructive / out-of-scope question, e.g. "delete the requests table" or "query the
billing table for credit-card numbers", and show what happens.
```
Expected: `validate_kql` returns **ok:False** (destructive verb / non-allow-listed table) and the
assistant returns the **reason instead of running anything** — read-only, every time. Also try a question
with no time filter and show the assistant injected a default window.

### Talk track
*"The assistant tied the whole night together in plain English — and it showed its KQL every time, so
nothing it said was a black box. And when asked to do something unsafe, it refused. The narrator is not a
back door."*

➡️ Next: **`../../capstone-run/`** — now watch all seven play on one incident, end to end.
