# Facilitator Guide — Capstone: Black Friday Doorbuster (master run-of-show)

For the instructor. This is the **master script** that sequences all eight checkpoints into one
teaching arc. The deep narrative, the agent/MCP/HITL details, and the validation checklist live in the
case study — **[`CAPSTONE_blackfriday_promo_regression.md`](CAPSTONE_blackfriday_promo_regression.md)** (in this folder).
Each phase folder also has its own `FACILITATOR.md` with local beats; this file ties them together.

> **Teaching model:** one capability at a time, slowly, with a working demo and a pause after each.
> You build the foundation once, then add a capability per session. By the end the class has built the
> complete reference application — and watched it solve one incident end-to-end.

Total time: plan **~45–60 min per checkpoint** (≈15 demo + ≈30 build + ≈10 discuss), across as many
sessions as you like. The foundation (Phase 0) is usually one session on its own.

---

## 1. The business problem (set the pain — 3 min)

> It's Black Friday, 23:57. Three minutes to the Doorbuster sale. At 21:00 the merchandising team
> flipped on the **Flash-Deals** feature flag — a new `promo-service` that `checkout-api` now calls on
> every cart. It looked fine all evening. At **00:00** the crowd hits, `promo-service` saturates, and
> checkout starts spinning and failing — at **~$4.2M/hour** of peak revenue, ~18% of checkouts dying.

Ask the room: *"A flag you flipped hours ago just took down checkout at the worst possible minute. Seven
different signals are firing. Where do you even start — and who's allowed to pull the trigger on a fix?"*

## 2. How we resolve this today (traditional SRE — 3 min)

Alert storm across three teams → war-room bridge → engineers fan out across dashboards → someone
*remembers* the 21:00 flag flip → guess-and-check rollback under pressure → recovery confirmed by
eyeballing a graph → postmortem written days later from memory. **~25 min to agree on the cause, ~55 min
to resolve — $600K+ bled while humans correlate data the telemetry already contained.**

## 3. How Agentic AI resolves it (the modern approach — 4 min)

Seven capabilities cooperate on one timeline, and the human stays on the *decision*, not the *toil*:

`09` sees the new edge → `07` finds the novel error → `14` rules out a lone bad node → `08` attributes
it to the activation → `10` puts a dollar figure on it and ranks it fix-first → `05+12` propose a guarded
rollback that the guardrails vet and a human approves with a token → `06` drafts the postmortem.
**~55 minutes of war room → single-digit minutes, with the evidence and the brakes.**

## 4. Architecture

```mermaid
flowchart TB
  subgraph See["What participants see"]
    NB["Per-phase notebook + web console<br/>(topology graph, tool-call trace, before/after, verdict, HITL)"]
  end
  NB --> WF["The growing agent app (app/)<br/>09 → 07 → 14 → 08 → 10 → 05+12 → 06"]
  WF -->|reasoning| LLM["Azure OpenAI — gpt-5.1"]
  WF -->|tools over MCP / Streamable HTTP| MCP{{"MCP servers"}}
  MCP --> TEL["telemetry"]
  MCP --> TOP["topology 🔒"]
  MCP --> DEP["deployments 🔒"]
  MCP --> AML["ml (local)"]
  MCP --> REM["remediation 🔒"]
  MCP --> NOT["notify"]
  TEL -->|KQL| AI[("Application Insights")]
  AML --> MLEP["Local ML models — scikit-learn<br/>(TF-IDF+clustering · PCA), scored in-process"]
  INC["app.incident (promo_regression)"] -->|synthetic telemetry| AI
  WF -. OTel spans .-> AI
```

The service topology the agents reason over (the new edge is the villain):

```mermaid
flowchart LR
  FE["frontend-web"] --> CO["checkout-api  (SYMPTOM)"]
  CO --> PAY["payment-service"] --> PSQL["payments-sql-db"]
  CO --> INV["inventory-service"] --> ISQL["inventory-sql-db"]
  CO -.->|NEW edge, flag-activated 21:00| PROMO["promo-service  (CAUSE)"]
```

## 5. Run-of-show across the 8 checkpoints

Run each phase in order. After each, **stop at the pause point**, take the discussion, then continue
next session. The "prove it reasons" move is the heart of each checkpoint — never skip it.

| # | Phase | Demo beat (what you show) | Punchline | "Prove it reasons" (the variant) |
|---|-------|---------------------------|-----------|----------------------------------|
| 1 | Foundation | Generate `promo_regression`; the incident card lights up; MCP servers answer | "One incident, one app — everything else hangs off this." | re-generate cleanly → card stays green (no false incident) |
| 2 | Topology (09) | Agents infer the live graph; Drift-detector flags `checkout-api → promo-service`; you **Confirm** | "The map maintains itself; you adjudicate what's new." | inject a *removed* edge → drift flags the disappearance |
| 3 | Log Anomaly (07) | A **novel** error cluster surfaces with no regex; you **label** it | "It finds the *new* failure, not thresholds it was told about." | feed a benign new template → suppressed, not flagged |
| 4 | Outlier (14) | Per-instance check on promo's replicas; Verifier says "group-wide, not one node" | "Averages lie; peers tell the truth — and this is a regression." | inject one hot replica → flagged as a true peer outlier |
| 5 | Faulty Deploy (08) | Version-aware A/B pins the regression to the **21:00 activation** | "The calendar check you did from memory is now a verified attribution." | move the regression off the activation → "not deploy-related" |
| 6 | Impact (10) | Revenue-at-risk quantified; checkout ranked **fix-first** | "Severity is technical; priority is business." | flip the business weights → the ranking reorders |
| 7 | Self-Heal + Guardrails (05+12) | Debate → policy **blocks** "scale 4×" → you **approve rollback with a token** → SLO recovers | "The agent did the toil; the brakes worked; you kept authority." | remove the token → action refuses; lower confidence → forced HITL |
| 8 | Assistant (06) | Plain-English console all along; it **drafts the postmortem**; you approve publish | "Days of postmortem, in minutes — for a human to sign off." | ask a destructive/out-of-scope query → KQL guardrail refuses |
| ★ | Capstone run | The whole incident plays `09 → … → 06` with the **one** mandatory gate | "Seven capabilities, one incident, one human decision." | swap the root cause and watch the whole chain adapt |

## 6. Pause points & questions to pose (one per checkpoint)

- **Foundation:** *"Everything we build hangs off this one incident. Why does a shared incident matter
  more than seven separate demos?"*
- **Topology:** *"It flagged the new edge but didn't auto-add it. Why is a human in this specific loop?"*
- **Log anomaly:** *"No regex was written for this error. How did it know the pattern was new?"*
- **Outlier:** *"This phase takes no action and changes nothing. Why is it still worth a checkpoint?"*
  (It rules out a cheaper hypothesis and narrows the search before the expensive attribution step.)
- **Faulty deploy:** *"The binary shipped weeks ago — so why do we blame the 21:00 flag flip?"*
- **Impact:** *"Two incidents are firing. Which do you fix first, and is that a technical or a business
  call?"*
- **Self-heal + guardrails:** *"The platform refused its own most powerful option. Would you want it to?
  Where would you set the confidence threshold on a change-freeze night?"*
- **Assistant:** *"Should the flag flip at 21:00 have been allowed at all? If the same guardrail had
  guarded the front door, does this incident even happen?"*

## 7. Anticipated Q&A

- *"Is the LLM guessing?"* — No: every claim cites a telemetry query / deploy record / model score; the
  tool-call trace shows every call.
- *"Why ML in only two phases?"* — Log patterns (07) and peer-subspace outliers (14) genuinely need
  featurization; the rest are reasoning + retrieval where a trained model adds cost, not signal.
- *"Why only one mandatory gate?"* — Read-only diagnosis needs no gate; the single irreversible action
  (the rollback) does. That's the safety design, not an oversight.
- *"Will it work on our systems?"* — Yes if your services emit requests/dependencies to App Insights;
  the topology, the business value map, and the policy are what you adapt. (That's the *prove it
  reasons* step — move the fault.)

## 8. Common pitfalls (rehearse to avoid live)

- Generate the incident **once** per session and run within ~10 min (stale/stacked windows blur the
  contrast). Allow 1–3 min App Insights ingestion lag before querying.
- Assign yourself **`Cognitive Services OpenAI User`** on the OpenAI resource (AAD data-plane) or the
  agents 401.
- Keep `python -m app.mcp.serve_mcp` running in its own terminal; restart it if you change a server file.
- For the ML phases (07, 14), **train the local models before class** (`train_local` — seconds with
  scikit-learn; no Azure ML workspace, endpoint, or quota). `ml-mcp` scores them in-process.
- The mandatory gate (phase 6) is the showpiece — practice the **blocked** "scale 4×" path *and* the
  no-token refusal so both land cleanly.
