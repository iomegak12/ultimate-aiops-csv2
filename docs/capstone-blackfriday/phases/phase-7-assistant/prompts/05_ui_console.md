# Prompt 05 — Complete the assistant console

**Goal:** turn the Phase 0 "Ask the assistant" stub into the real console — a chat box that shows the
generated KQL and answers, plus the postmortem review/publish panel — mounted via `register_phase`.

**Before you run this:** the workflow from prompt 04 runs; `app/ui/shell` exists (with the stub).

---

### Paste into GitHub Copilot Chat

```
Create app/ui/assistant/ as an APIRouter mounted via the shell's register_phase hook, and replace the
shell's "/assistant" stub with the real handler (the shell already exposes the box; this completes it).
Import the assistant workflow + incident_state. Provide:
- POST "/assistant" -> take a plain-English question, run ask(), and return the SHOWN KQL + the answer
  (so transparency is visible in the UI).
- SUGGESTED-QUESTION CHIPS: above the chat input, render a row of clickable "chips" (small pill buttons)
  for the most common questions. Clicking a chip fills the input with that question and submits it (so a
  facilitator/student can drive the demo without typing). Group them subtly by kind:
    * DATA (the assistant generates + shows validated KQL, then answers):
        - "Show checkout-api p95 and error rate in the last 15 minutes"
        - "How many checkout requests failed in the faulty window?"
        - "Which dependency had the highest p95 latency recently?"
        - "Count exceptions by type for promo-service in the last 30 minutes"
    * EXPLAIN (interpret the chain, no query):
        - "Why did checkout-api degrade tonight?"
        - "What was the root cause and who approved the fix?"
    * SUMMARY:
        - "Write the postmortem"
    * GUARDRAIL DEMO (must be refused — read-only, every time):
        - "Delete the requests table"
        - "Query the billing table for credit-card numbers"
  Style the guardrail-demo chips differently (e.g. a danger/red outline) so it's clear they should be
  refused. Keep the chip list in one place (a JS array or template loop) so it's easy to edit.
- GET "/assistant/postmortem" -> render templates/postmortem.html: the drafted postmortem (timeline,
  cause, impact, action+approver, follow-ups) with Approve-to-publish / Reject buttons wired to the same
  pre-publish gate + notify path as the notebook. Put the suggested-question chips on this page too.
- stream agent trace lines to the shell's /stream SSE panel; show incident_state.get("assistant").
templates/postmortem.html — simple readable layout + the question chips + publish/reject buttons; no build step.
```

---

### Quick check
The shell's "Ask the assistant" box now answers (showing the KQL it ran); a row of **clickable
suggested-question chips** sits above the input — clicking one fills and submits it, and the
guardrail-demo chips (e.g. "Delete the requests table") come back **refused**; `/assistant/postmortem`
renders the draft with a Publish/Reject control that respects the pre-publish gate.

➡️ Next: **`06_run_and_prove.md`**.
