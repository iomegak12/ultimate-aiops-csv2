# Prompt 04 — Wire the workflow (handoff Q&A + postmortem draft → pre-publish HITL → hand-off)

**Goal:** run the assistant as a handoff team for plain-English Q&A over the incident, then draft the
postmortem from the whole `incident_state` and **gate publish behind a human**. Built in a notebook cell
(becomes `app/agents/assistant/workflow.py`).

**Before you run this:** the agents (prompt 02) and KQL guardrails (prompt 03) exist; `serve_mcp` running.

---

### Paste into GitHub Copilot Chat

```
Using the Microsoft Agent Framework, write notebook code orchestrating the assistant as a HANDOFF team
with KQL guardrails, OTel, and the incident_state hand-off. Shared commons: from app.agents.common import
runtime, hitl, observability, incident_state. from app.agents.assistant import kql_guardrails.

1. observability.span("assistant") wraps each interaction; ToolTrace lines for the UI.
2. ask(question, on_step) — async, open the MCP tools with AsyncExitStack; Router classifies; route to
   Querier (validate_kql -> show KQL -> run) / Explainer / Summarizer; return the answer with the KQL/
   evidence shown. (Demonstrate a couple: "show checkout 5xx by version since 21:00"; "which dependency
   drove the latency?"; "how many customers were affected?")
3. draft_postmortem() — Summarizer builds the postmortem from incident_state.get_findings(): timeline,
   root cause (21:00 flash-deals-flag-on activation), business impact (~$760K/hr), action (rollback) +
   approver, recovery, and follow-ups (incl. a model-drift note -> Lab 13). Return the draft text.
4. PRE-PUBLISH HITL — hitl.gate("Publish postmortem?", proposal=draft, evidence=incident_state.
   get_findings(), flavour="pre_publish"). On approve -> notify create_ticket / draft_teams to "publish";
   on reject -> keep as draft. hitl.audit(...).
5. HAND-OFF — incident_state.record_finding("assistant", {postmortem:<text>, published:bool}).
6. Run it: ask a couple of questions (print KQL + answer), then draft_postmortem(), reach the publish
   gate, approve, and print incident_state.get("assistant").
```

---

### You should get
The assistant answers questions with **visible, validated KQL**, drafts a coherent postmortem from the
full chain, and gates publish behind you; `incident_state.get("assistant")` holds the approved postmortem.

➡️ Next: **`05_ui_console.md`**.
