# CAPSTONE — Black Friday Doorbuster: the promo that nearly broke checkout
### Agentic AIOps Lab Series — *integrated capstone case study & facilitator guide*

> **Read the foundation (`00_…`) and the component labs first.** This capstone does not introduce a
> new capability; it **weaves seven existing capabilities into one incident** so experienced
> practitioners can see how they cooperate on a real problem instead of in isolation.
>
> **Customer:** Contoso Retail (global online retailer) · **Event:** Black Friday "Doorbuster" sale ·
> **Scope (Core+):** Labs **09 → 07 → 14 → 08 → 10 → 05 + 12**, narrated by **06** ·
> **Root cause:** a last-minute promo **feature-flag activation** (regression under sale load) · **Resolution:** full closed-loop self-healing
> with a mandatory human approval · **Local ML (scikit-learn):** embeddings+clustering (07), PCA (14), trained & scored locally; none for the rest.
>
> **Definition of done = the combined validation checklist in §13.**
>
> **Spec ↔ build-guide mapping.** This file is the *design spec*. The build-along guide (`phases/`)
> realizes it as **8 checkpoints**: Checkpoint #1 = **Foundation** (the shared `app/`, assumed
> pre-built in this narrative), then the spec's **Phase 1…7 map 1:1 to guide `phase-1…7`**. The spec's
> **Phase 0 is a narrative governance *framing*** (the change-freeze bookend) — **not a build
> checkpoint**; it lives in the guide's facilitator notes and Phase 6's `policy.yaml` (`change_freeze`).

---

## 1. Header & metadata

| Field | Value |
|---|---|
| Title | Black Friday Doorbuster — the promo that nearly broke checkout |
| Customer / system | Contoso Retail — checkout platform (the foundation's fixed 4-service topology) |
| Incident window | T‑3h (21:00, Flash-Deals flag flipped on) → T+30m (resolved & postmortem drafted) |
| Capabilities woven | 09 Topology · 07 Log Anomaly · 14 Outlier · 08 Faulty Deploy · 10 Impact · 05 Self-Healing · 12 HITL & Guardrails · 06 GenAI Assistant (console) |
| Orchestration arc | discover → detect → localize → attribute → prioritize → **govern & heal** → learn |
| The human's job | Confirm a new dependency; approve **one** irreversible action with a token; approve the postmortem |
| Sanctioned pull-ins | Labs 01 (RCA) / 02 (anomaly) / 03 (correlation) may appear as *upstream signals*; the capstone **teaches** only the labs above |

---

## 2. Executive summary

At 21:00 the night before Black Friday, Contoso's merchandising team **flipped on the Flash-Deals
feature flag** — activating a `promo-service` (dark-launched weeks earlier) that `checkout-api` now
calls on every cart to compute doorbuster discounts. It had only ever run under light staging load.
When the sale opened at **midnight** and traffic surged, `promo-service` exhausted its connection pool
and began injecting latency and 5xx errors into checkout — the revenue path that earns **~$4.2M/hour**
at peak. At the trough, ~18% of checkouts were failing, putting
**~$760K/hour and ~9,400 shoppers** at risk.

A manual NOC would have spent the storm correlating dashboards on a bridge call. Instead, the agentic
platform ran the incident on one timeline: it had already flagged the new dependency, surfaced the
**novel error signature**, **ruled out** a single bad node, **attributed** the regression to the
21:00 deploy, **quantified** the revenue impact, then **proposed a guarded rollback** that a human
**approved at the HITL gate**. The SLO recovered within minutes; the assistant drafted the postmortem
for review. **The agents did the toil; the human kept the authority.**

---

## 3. Business problem statement

Checkout is the money path. On the single highest-revenue night of the year, a change made hours
earlier turns the busiest moment into the most fragile one. The operational questions are not new —
*what broke, what changed, who's affected, what do we do, and is it safe?* — but on Black Friday there
is **no time to answer them serially by hand**, and **no appetite for a bot doing something
catastrophic at 2 a.m. on a low-confidence guess.**

**The teaching question for a 30-YOE audience:** you have already built seven capabilities in
isolation. *How do they actually cooperate on one incident — what fires when, what each one hands to
the next, and where exactly does the human stay in control?* This case study answers that end to end.

---

## 4. The scenario in full

### 4.1 The system (fixed foundation topology)

```
frontend-web ──▶ checkout-api ──┬──▶ payment-service ──┬──▶ payments-sql-db
                                │                      └──▶ payment-gateway
                                └──▶ inventory-service ────▶ inventory-sql-db
```

Four instrumented services (`cloud_RoleName`), each behind a load balancer with multiple instances
(`cloud_RoleInstance`). This is the same topology every lab uses.

### 4.2 The change that seeds the incident — a "feature flag" flipped on (T‑3h, 21:00)

> **In plain English (the light-switch story).** A *feature flag* is just an **on/off light switch**
> for a feature. The Flash-Deals code was put in the wall **weeks earlier** — *before* the sale "don't
> touch" freeze — but its switch was **OFF**: customers couldn't see it and `checkout-api` never really
> called `promo-service`. At **21:00** someone **flips the switch ON** so the promo is ready for
> midnight. Now, for the first time, `checkout-api` actually talks to `promo-service`. In the quiet
> evening it looks fine. At **midnight**, thousands of shoppers pour through that switch at once and the
> thin wiring behind it — a connection pool sized for a trickle, not a flood — **overheats**.

```
frontend-web ──▶ checkout-api ──┬──▶ payment-service ──┬──▶ payments-sql-db
                                │                      └──▶ payment-gateway
                                ├──▶ inventory-service ────▶ inventory-sql-db
                                └┄┄▶ promo-service   ◀── edge goes LIVE when the flag flips ON (21:00)
```

So nothing was *deployed* during the freeze — the code was already there. **But flipping the switch on
is itself a change**, and that's where it goes wrong. Two things make it dangerous:

1. **It's a newly-active dependency** — `checkout-api` now calls `promo-service` **synchronously** on
   every cart; the canonical topology map never saw this edge *in use* until 21:00.
2. **It was validated under the wrong conditions** — staging traffic is a trickle; a connection pool
   that's fine at 50 rps collapses at 5,000 rps. Under midnight load `promo-service` saturates, adding
   ~480ms p95 and intermittent 500s that propagate up into `checkout-api`.

The platform's SLO for `checkout-api`: **p95 < 800ms, error-rate < 1%**. During the incident, p95
climbs to ~1.3s and error-rate to ~4.6%.

### 4.3 Platform architecture — how the pieces connect

The operator talks to one console; the agent teams reason with gpt-5.1 and act **only** through scoped
MCP servers; the destructive servers (🔒) refuse to act without a HITL approval token; everything is
observed back into App Insights.

```mermaid
graph TD
    OP["👤 Operator<br/>(human-in-the-loop)"]

    subgraph UI["UI Shell — FastAPI + SSE"]
        CONSOLE["06 GenAI Assistant console<br/>incident card · live reasoning · HITL actions"]
    end

    subgraph RT["Agent Runtime — Microsoft Agent Framework"]
        AGENTS["Capability agent teams<br/>09 · 07 · 14 · 08 · 10 · 05"]
        COMMON["agents/common<br/>hitl · guardrails · memory · observability"]
    end

    subgraph MCP["Federated MCP Servers — Streamable HTTP"]
        TEL["telemetry-mcp"]
        TOP["topology-mcp 🔒"]
        DEP["deployments-mcp 🔒"]
        AML["ml-mcp (local)"]
        REM["remediation-mcp 🔒"]
        NOT["notify-mcp"]
    end

    subgraph AZ["Azure"]
        AI["Application Insights<br/>+ Log Analytics"]
        AOAI["Azure OpenAI gpt-5.1"]
    end

    MLLOCAL["Local ML models — scikit-learn<br/>(TF-IDF+clustering · PCA), in-process"]
    PROD[("Production services")]
    CH["Teams / PagerDuty"]

    OP <--> CONSOLE
    CONSOLE <--> AGENTS
    AGENTS --- COMMON
    AGENTS --> TEL
    AGENTS --> TOP
    AGENTS --> DEP
    AGENTS --> AML
    AGENTS --> REM
    AGENTS --> NOT
    AGENTS -. reasoning .-> AOAI
    TEL --> AI
    TOP --> AI
    DEP --> AI
    AML -. loads .-> MLLOCAL
    REM -. guarded action .-> PROD
    NOT --> CH
    COMMON -. OTel spans .-> AI
```

---

## 5. Traditional SRE response (the "before")

Without the agentic platform, the night looks like this:

1. **00:00 — Doors open.** Traffic surges; everything is green for a few minutes.
2. **~00:05 — Alert storm.** Dozens of alerts fire at once: frontend timeouts, checkout 5xx,
   payment retries, latency breaches. PagerDuty lights up; three teams get paged for what is *one*
   problem. Nobody yet knows they're the same incident.
3. **~00:10 — Bridge call.** An incident commander opens a war-room. Engineers fan out across
   dashboards — APM, log search, the deploy calendar — each on a different hunch.
4. **~00:25 — Correlation by tribal knowledge.** Someone *remembers* "didn't merchandising push
   something last night?" The deploy calendar is checked manually. Maybe. The new `promo-service`
   isn't on the architecture diagram (it's two days old), so its role is argued about.
5. **~00:40 — Guess-and-check.** Should we scale promo? Roll it back? Restart checkout? With revenue
   bleeding, someone makes a judgment call under pressure, often the *biggest* action ("scale
   everything"), because it feels safest.
6. **~00:55 — Resolution.** A rollback is finally run by hand. Recovery is confirmed by eyeballing a
   dashboard. The postmortem is written days later from memory.

**The cost:** ~25 min to even agree on the cause, ~55 min to resolve. At ~$4.2M/hr peak with ~18% of
checkouts failing, that's **well over $600K of revenue bled** while humans correlated information that
the telemetry already contained — plus alert fatigue, a noisy escalation, and a fuzzy postmortem.

The bottleneck was never a lack of data. It was the **human serial work** of stitching it together.

---

## 6. The agentic shift (the thesis)

The platform doesn't replace the human — it removes the *toil between the signals and the decision*,
and puts a consistent, audited **brake** on the one step that matters.

| Phase of the incident | Traditional (manual NOC) | Agentic (this platform) |
|---|---|---|
| **Govern the change** | Last-minute flag flip, no gate | A change-freeze guardrail (Lab 12) should gate the flag-flip at the front door (Phase 0) |
| **Know the topology** | Stale Visio; new edge missing | 09 inferred the newly-active edge at 21:00 and asked a human to confirm it |
| **Detect** | Alert storm, 3 teams paged | 07 surfaces the *novel* error signature directly from a healthy baseline |
| **Localize** | "Some requests are slow, randomly" | 14 checks per-instance, rules out a lone bad node → points at a service-wide regression |
| **Attribute** | Tribal memory + manual calendar check | 08 pins it to the 21:00 activation via change-aware A/B |
| **Prioritize** | Severity by gut feel | 10 quantifies revenue-at-risk and ranks checkout fix-first |
| **Remediate** | Guess-and-check, biggest action | 05 proposes the *least-invasive* guarded fix; a debate vets it |
| **Govern** | "Be careful" | 12 blocks the risky alternative; the human approves the safe one with a token |
| **Verify** | Eyeball a dashboard | 05's Validator confirms SLO recovery, else auto-rollback + page |
| **Learn** | Postmortem days later | 06 drafts the postmortem in minutes for human review |

**Punchline for the room:** *agents compress the timeline from ~55 minutes to single digits and keep
the human on the **decision**, not the **toil**.*

---

## 7. The incident timeline — seven phases

One incident clock. Each phase names the lab in the spotlight, its agents, the MCP servers/tools it
calls, its ML touchpoint, and **where (if anywhere) a human gate fires**. The **06 GenAI
Assistant** runs across *all* phases as the operator's console (see §8).

> **How a phase starts.** Agents don't "sense" anything on their own — each phase is *invoked*. The
> live incident begins when a **metric detector raises the incident card** and **a human clicks
> _Investigate_** (the human-in-the-loop start used in the labs; see Phase 2's **Trigger** for the full
> chain). From there the phases run as a **sequential hand-off** — each agent team is passed the prior
> phase's findings (service, time-window, verdict) as its input, so "what fires next" is the workflow
> advancing, not another detector going off.

### 7.0 The arc at a glance — decision flow

Read top to bottom: each phase produces a signal; diamonds are **human or policy decisions**. Notice
there is exactly **one mandatory, token-gated decision** (Phase 6) before production is touched.

```mermaid
flowchart TD
    P0["Phase 0 (pre-event) · Lab 12 change-freeze guardrail<br/>SHOULD gate the flag-flip — bypassed in this incident"] --> START
    START(["T-3h · Flash-Deals flag flipped ON<br/>promo-service goes live"]) --> P1

    P1["Phase 1 · Lab 09 Topology<br/>infer graph → detect NEW edge<br/>checkout-api → promo-service"]
    P1 --> G1{"HITL (selective):<br/>confirm new edge?"}
    G1 -- reject --> X1["map unchanged"]
    G1 -- confirm --> M1[("canonical map updated 🔒")]

    M1 --> P2["T-0 · Phase 2 · Lab 07 Log Anomaly<br/>novel error cluster on promo calls"]
    P2 --> G2{"HITL (selective):<br/>label cluster"}
    G2 --> P3["T+8m · Phase 3 · Lab 14 Outlier<br/>per-instance peer check"]
    P3 --> D3{"one bad node<br/>or group-wide?"}
    D3 -- "one node" --> N3["drain / replace path<br/>(not this incident)"]
    D3 -- "group-wide shift" --> P4

    P4["T+12m · Phase 4 · Lab 08 Faulty Deploy<br/>change-aware A/B → attribute to the 21:00 activation"]
    P4 --> P5["T+15m · Phase 5 · Lab 10 Impact<br/>$ at risk → rank fix-first"]
    P5 --> P6["T+18m · Phase 6 · Lab 05 Self-Healing<br/>Remediator ⇄ Risk-reviewer propose rollback"]

    P6 --> GP{"Lab 12 Policy/Guardrail<br/>evaluate proposed action"}
    GP -- "scale 4× — blast radius" --> BLK["BLOCKED by policy"]
    GP -- "rollback — 1 service" --> G6{"HITL (mandatory):<br/>approve with token?"}
    G6 -- reject --> ESC["escalate / page on-call"]
    G6 -- approve --> EXEC["Executor: guarded rollback 🔒"]
    EXEC --> VAL{"Validator:<br/>SLO recovered?"}
    VAL -- no --> RB["auto-rollback + page"]
    VAL -- yes --> P7["T+30m · Phase 7 · Lab 06 Assistant<br/>draft postmortem"]
    P7 --> G7{"HITL (pre-publish):<br/>approve publish?"}
    G7 --> DONE(["Incident closed + postmortem"])
```

---

### Phase 0 — The change that should have been gated · *before the event* · Lab 12 (front door)

**Plain English.** Before the sale, there should be a **rule**: *"during the big sale, nobody flips a
risky switch on the checkout path unless a safety checker says OK."* That safety checker is the **same
Lab 12 policy engine** we use at the very end to approve the fix.

**What should have happened.** The 21:00 flag-flip is exactly the kind of consequential action Lab 12
governs — its policy explicitly includes **change-freeze / time-of-day** windows. Routed through the
guardrail, the flip would have hit a **change-freeze block**: *"high-risk activation on the checkout
path during a sale freeze → require approval + proof of a peak-load test."* Either it's stopped, or a
human knowingly accepts the risk **on the record**.

**What actually happened.** The flag was flipped **outside** that guardrail — a manual toggle in the
promo tool, never routed through policy. So the brake that exists at the *end* of this story was simply
**not present at the front**. That is the whole point:

> **The same policy engine should guard the front door (changes) and the back door (fixes).** This
> incident is possible only because it guarded one and not the other.

*No agent acts in Phase 0 — it frames why the incident was possible and sets up the governance bookend
that closes in Phase 6. (HITL gate: none here; it's the gate that was missing.)*

---

### Phase 1 — Change lands · **T‑3h (21:00)** · Lab 09 Topology & Dependency Mapping

**What's happening.** The Flash-Deals **flag is flipped on**. `checkout-api` quietly starts *actually
calling* a service the canonical map has never seen in use.

**Agents.** `Discovery` aggregates the `dependencies` telemetry and infers edges by call volume/recency
→ `Verifier` filters noise and reconciles against the known graph → `Drift-detector` diffs the inferred
graph against the canonical one and finds a **new edge**: `checkout-api → promo-service`.

**MCP servers / tools.** `telemetry-mcp.query_kql` (aggregate observed dependency calls);
`topology-mcp.get_topology` (read current graph), `topology-mcp.update_topology` (**guarded** — write
the refreshed graph).

**ML touchpoint.** None — graph construction is aggregation + reasoning over observed calls (justified in
Lab 09 §6).

**HITL gate — *selective*.** A *new* canonical edge is consequential (a wrong auto-added edge would
poison every downstream diagnosis), so the new edge routes to an operator: **"Is `checkout-api →
promo-service` real?"** The on-call confirms ("yes, Flash-Deals for the sale"); `update_topology`
versions and refreshes the map. *The future villain is now on the map — and the platform knows it's new.*

**Beat:** the map maintains itself, and the human only adjudicates what's genuinely new.

---

### Phase 2 — Storm breaks · **T‑0 (00:00)** · Lab 07 Log Anomaly Detection

**What's happening.** Doors open. Within minutes `checkout-api` p95 climbs and 500s appear. Logs fill
with a message no regex was ever written for.

**Trigger — how this phase starts (the Parser doesn't sense the storm).** The Parser is a *worker*, not
a sensor; it only runs once the workflow is kicked off, and the "knowing" happens **upstream of it**:

1. A **metric breach is detected** — `checkout-api` p95 > 800ms / error-rate > 1%. *In production* this
   is an **Azure Monitor alert rule** (a log/KQL alert that evaluates the SLO every minute); *in the lab
   demo* the breach is surfaced by **`telemetry-mcp.get_service_health`** over the (fast-forwarded)
   window, which raises the incident card deterministically without waiting on live alert latency.
2. The breach **raises the incident card** in the UI shell — the foundation's "triggering signal."
3. **A human clicks _Investigate_** (how the labs are built today — a human-in-the-loop start), which
   POSTs to the Log-Anomaly capability endpoint and **starts the Lab 07 workflow**.
4. The orchestrator hands the **Parser** the incident's `{ service: checkout-api, time-window }`. *Only
   now* does the Parser pull logs — for exactly that service and window.

So a metric detector + the incident card know the storm broke; the operator chooses to investigate; the
Parser is simply handed *where* and *when* to look. (Metrics are the smoke alarm; the Parser is the
investigator sent in afterward.)

**Agents.** `Parser` pulls and structures the raw `traces`/`exceptions` → `Detector` embeds them and
scores against the healthy log corpus, finding a **novel cluster** (a `promo.discount.timeout`
template surging ~6× over baseline) → `Explainer` summarizes: *"new error signature, concentrated on
calls to `promo-service`, absent from the healthy baseline."*

**MCP servers / tools.** `telemetry-mcp.query_kql` (pull traces/exceptions);
`ml-mcp.score(model="log")` (local embeddings + clustering → `{template, nearest_cluster, distance, is_novel}`).

**ML touchpoint.** **Local embeddings + clustering** (scikit-learn TF-IDF + clustering), trained locally
and scored **in-process** via `ml-mcp` — no Azure ML (text patterns need featurization — Lab 07 §6).

**HITL gate — *selective*.** The novel cluster is surfaced to the operator to **label** ("real
problem" vs "benign") — this both confirms the signal and improves the model. Confirmed novel patterns
are remembered so benign ones auto-suppress next time.

**Beat:** detection without pre-written rules — the platform finds the *new* failure mode, not just
threshold breaches it was told about.

---

### Phase 3 — Is it one bad node, or the whole service? · **T+8m** · Lab 14 Peer-Group Outlier Detection

**What's happening.** Before blaming the whole service, rule out the cheap explanation: a single noisy
replica. `promo-service` runs several instances behind its load balancer.

**Agents.** `Outlier-finder` gathers per-instance feature vectors for all `promo-service` instances
(same `cloud_RoleName`) and scores them with the **PCA** model → the worst replica (`promo-service-1`)
shows the highest reconstruction error. `Verifier` then applies the decisive check: *is this one
instance diverging from healthy peers, or is the **whole peer group shifting together?*** It's the
latter — every replica is degrading in lockstep as load ramps.

**MCP servers / tools.** `telemetry-mcp.query_kql` (per-instance vectors, grouped by
`cloud_RoleInstance`); `ml-mcp.score(model="peer")`, `ml-mcp.list_models` (local PCA peer-outlier scoring).

**ML touchpoint.** **Local PCA** model (scikit-learn; reconstruction error in the peer subspace), trained
locally and scored **in-process** via `ml-mcp` — no Azure ML (Lab 14 §6).

**HITL gate — none here.** Lab 14's HITL gates a *drain/replace* action; here the Verifier's verdict
is *"not a single outlier — a group-wide shift,"* which per Lab 14 is **a service issue, not a peer
outlier.** No node action is taken; the finding is handed forward.

**Beat (the bridge):** *"It isn't one sick node — the entire `promo-service` peer group moved
together. That's not an outlier; that's a regression. So **who changed `promo-service`?**"* → Phase 4.

---

### Phase 4 — What changed · **T+12m** · Lab 08 Faulty Deployment Detection

**What's happening.** A service-wide regression on a dependency that went **live** three hours ago is a
*change* until proven otherwise — even though the binary shipped weeks earlier, the **activation** (the
21:00 flag-flip) is the release that actually matters.

**Agents.** `Comparator` runs a **change-aware** pre/post A/B split at the **21:00 activation** time →
`Attributer` pins the divergence to the Flash-Deals activation (and the dark-launch build `9f3a1c`
behind it): p95 +480ms, error-rate +4.1%, plus the newly-active dependency edge → `Decision` concludes:
*"regression attributable to the 21:00 activation; recommend turning Flash-Deals back off (roll back the
change)."*

**MCP servers / tools.** `telemetry-mcp.query_kql` (pre/post windows);
`deployments-mcp.recent_deployments`, `deployments-mcp.deployment_diff` (what shipped),
`deployments-mcp.request_rollback` (**guarded** — held for Phase 6); `notify-mcp.draft_teams` (announce).

**ML touchpoint.** None by default (statistical A/B + significance testing). An optional regression model
is an advanced add-on — the lab deliberately shows "not everything needs ML."

**HITL gate.** Lab 08's gate is on the **rollback action** — deferred to Phase 6, where it merges with
the self-healing approval gate (the platform doesn't ask the human twice).

**Beat:** the deploy calendar that a human checked from memory at 00:25 in the old world is now a
**verified causal attribution** at T+12m.

---

### Phase 5 — Who's hurt, and how much · **T+15m** · Lab 10 Business / User Impact Analysis

**What's happening.** "checkout is degraded" is a technical fact. *Priority* is a business fact.

**Agents.** An `Impact-scorer` maps the technical signal through the topology to the affected
**user journey** (checkout = revenue-bearing) and quantifies it: ~18% of checkouts affected, **~$760K/hr
at risk, ~9,400 shoppers**, using the `business_value_map`. A `Prioritizer` ranks it **fix-first**
against any concurrent noise (e.g. a cosmetic inventory glitch ranked low).

**MCP servers / tools.** `telemetry-mcp.query_kql` (transaction volume, affected users);
`topology-mcp.get_topology` (trace the service to the journey it serves, walking the returned graph).

**ML touchpoint.** None — signal-to-business mapping is config + reasoning (Lab 10 §6).

**HITL gate — *selective*.** The operator can adjust/override the **business weights** (judgment about
what a failed checkout is worth); overrides are remembered for consistency.

**Beat:** *"severity is technical; priority is business."* This is the number that justifies acting
*now* and is the headline of the postmortem.

---

### Phase 6 — Heal under control · **T+18m** · Lab 05 Self-Healing **+** Lab 12 HITL & Guardrails

**What's happening.** Diagnosis is complete and evidence-backed. Now — and only now — the platform
proposes to touch production, behind every brake the series teaches.

**Agents (Lab 05).** `Diagnoser` consolidates the chain (novel error → group-wide regression → 21:00
activation `9f3a1c` → revenue impact) → `Remediator ⇄ Risk-reviewer` **debate the fix in a
group-chat**: the Remediator proposes the *least-invasive* effective action — **turn Flash-Deals back
off (roll back the activation)** via `deployments-mcp.request_rollback`, single-service blast radius —
i.e. *flip the switch back off*; the Risk-reviewer weighs it against a tempting but blunt alternative —
*"just scale `promo-service` 4× across the fleet"* — and flags its blast radius and cost. They converge
on **rollback** with confidence 0.91.

**The governance layer (Lab 12).** Every consequential action routes through the shared
**Policy/Guardrail supervisor** before anything executes. It evaluates against `policy.yaml`:

- **Rollback of one service**, confidence 0.91 ≥ threshold, on the action allow-list, blast-radius = 1
  service → **require-approval** (route to HITL).
- The **"scale 4× across the fleet"** alternative → **blocked**: blast radius exceeds the cap (and a
  cost guardrail trips). *The platform refuses the risky action on its own — a live teaching moment.*

**The HITL gate — *mandatory, pre-action* (the safety centerpiece).** The `Approver` gate surfaces to
the operator: the proposed rollback, the **debate summary**, the **full evidence chain** from Phases
2–5, and the confidence. **Nothing executes without a valid approval token.** The operator approves.

**Execute → validate.** The `Executor` performs the guarded `request_rollback`. The `Validator`
rechecks the SLO (`telemetry-mcp.get_service_health` / `compare_windows`): `checkout-api` p95 falls back under 800ms
and error-rate under 1% within ~4 minutes → **resolved**, with a `RemediationAction` /
`PolicyDecision` audit entry. *Had it not recovered, the loop auto-rolls-back and pages on-call via
`notify-mcp.page_oncall`.*

**MCP servers / tools.** `telemetry-mcp.get_service_health`/`compare_windows`; `topology-mcp.get_topology`
(blast-radius reasoning over the returned graph); `deployments-mcp.request_rollback` (**guarded**); `remediation-mcp`
restart/scale/drain (**guarded**, the governed action surface); `notify-mcp.page_oncall`/`draft_teams`.

**ML touchpoint.** None — orchestration + guarded action + verification (Labs 05/12 §6).

**Beat:** *the agent did the toil and proposed the least-invasive fix; the guardrails blocked the
dangerous shortcut; the human held the authority on the one irreversible step; the Validator proved it
worked.*

---

### Phase 7 — Learn & close out · **T+30m** · Lab 06 GenAI Ops Assistant

**What's happening.** The incident is resolved; now capture the knowledge before everyone goes back to
the sale.

**Agents.** `Router` → `Querier`/`Explainer` → `Summarizer` assemble a **postmortem draft**: the
timeline (T‑3h deploy → T‑0 storm → T+18m rollback → recovery), the root cause, the quantified
business impact, the action taken and who approved it, and follow-ups.

**MCP servers / tools.** `telemetry-mcp.query_kql` (pull the evidence), `topology-mcp`/`deployments-mcp`
(context + deploy timeline), `notify-mcp.create_ticket`/`draft_teams` (publish on approval).

**ML touchpoint.** None — generative reasoning + retrieval (Lab 06 §6).

**HITL gate — *pre-publish*.** The drafted postmortem is **reviewed by a human before it's published**.

**Forward pointer (out of Core+ scope).** The night's abnormal traffic likely drifted the anomaly /
forecast models — a natural lead-in to **Lab 13 (MLOps for AIOps)**: model **drift detection /
retraining** behind an approver gate. Flagged here as the "models need care too" sequel; not built
in this capstone.

**Beat:** the postmortem that took days in the old world is a reviewed draft minutes after recovery.

### 7.8 The arc as a sequence — the operator's view

The same story as a conversation between the operator, the assistant/console, the agent teams, the MCP
servers, and Azure. The two shaded bands are the moments a human is asked to decide; the red band is the
**only** one that touches production.

```mermaid
sequenceDiagram
    autonumber
    actor OP as 👤 Operator
    participant UI as 06 Assistant / Console
    participant AG as Agent Teams
    participant MCP as MCP Servers
    participant AZ as Azure (App Insights)

    Note over OP,AZ: Phase 0 (pre-event) · the 21:00 flag-flip<br/>SHOULD have been gated by Lab 12 — it wasn't

    rect rgb(238,246,255)
    Note over AG,AZ: Phase 1 (T-3h) · Topology
    AG->>MCP: query dependencies (telemetry-mcp)
    MCP->>AZ: KQL over dependencies
    AZ-->>AG: new edge checkout-api → promo-service
    AG->>OP: HITL — confirm new edge?
    OP-->>AG: approve → update_topology 🔒
    end

    rect rgb(238,246,255)
    Note over AG,AZ: Phase 2 (T-0) · Log Anomaly
    AG->>MCP: score logs (ml-mcp, local)
    Note over MCP: score local model<br/>(TF-IDF + clustering, in-process)
    MCP-->>AG: novel cluster on promo calls
    AG->>OP: HITL — label cluster
    end

    Note over AG: Phase 3 (T+8m) · Outlier<br/>per-instance peer check →<br/>"group-wide shift, not one node"
    Note over AG: Phase 4 (T+12m) · Faulty Deploy<br/>change-aware A/B →<br/>attribute to 21:00 activation (build 9f3a1c)
    Note over AG: Phase 5 (T+15m) · Impact<br/>~$760K/hr at risk → fix-first

    rect rgb(255,235,235)
    Note over OP,AZ: Phase 6 (T+18m) · Self-Healing + Guardrails
    AG->>AG: Remediator ⇄ Risk-reviewer debate
    AG->>UI: propose rollback (confidence 0.91)
    Note over AG: Policy layer BLOCKS "scale 4×"
    UI->>OP: HITL — approve rollback with token?
    OP-->>AG: approve (token)
    AG->>MCP: request_rollback 🔒 (deployments-mcp)
    AG->>MCP: validate SLO (telemetry-mcp)
    MCP->>AZ: KQL p95 / error-rate
    AZ-->>AG: recovered ✓
    end

    rect rgb(238,246,255)
    Note over OP,AZ: Phase 7 (T+30m) · Postmortem
    AG->>UI: draft postmortem
    UI->>OP: HITL — approve publish?
    OP-->>UI: approve → notify-mcp
    end
```

---

## 8. 06 GenAI Assistant as the console (cross-cutting)

The assistant is not just Phase 7 — it is the **human-facing thread that binds the whole timeline**.
Throughout the incident, operators ask it plain-English questions and it translates them to **KQL it
shows them** (transparency), explains the results, and keeps the conversation as the incident's
running memory:

- *"Show me checkout 5xx by version since 21:00."* → version-aware query → confirms the post-deploy jump.
- *"Which dependency is contributing the latency?"* → ties the answer to `promo-service`.
- *"How many customers are affected right now?"* → echoes the Phase 5 impact number.
- *"Draft the postmortem."* → Phase 7.

**Guardrails on the assistant:** KQL is validated (allow-listed tables, time bounds, row caps; no
destructive queries); read-only for Querier/Explainer; **HITL before any publish**. It binds the
phases together *without* becoming a side-channel that bypasses the safety layer.

---

## 9. Cast of agents (consolidated)

| Phase | Lab | Agent | Role | Posture |
|---|---|---|---|---|
| 1 | 09 | Discovery | Infer edges from observed `dependencies` | read-only |
| 1 | 09 | Verifier | Filter noise, reconcile vs known graph | read-only |
| 1 | 09 | Drift-detector | Diff inferred vs canonical, find new edge | proposes canonical update (gated) |
| 2 | 07 | Parser | Pull & structure raw logs | read-only |
| 2 | 07 | Detector | Embed + cluster, flag novel cluster | read-only (scores) |
| 2 | 07 | Explainer | Summarize the novel signature | read-only |
| 3 | 14 | Outlier-finder | PCA-score per-instance vectors | read-only (scores) |
| 3 | 14 | Verifier | Rule out lone node vs group-wide shift | read-only |
| 4 | 08 | Comparator | Version-aware pre/post A/B | read-only |
| 4 | 08 | Attributer | Pin regression to a deploy | read-only |
| 4 | 08 | Decision | Recommend rollback | proposes action (gated) |
| 5 | 10 | Impact-scorer | Map signal → journey → $ / users | read-only |
| 5 | 10 | Prioritizer | Rank fix-first | read-only (weights gated) |
| 6 | 05 | Diagnoser | Consolidate the causal chain | read-only |
| 6 | 05 | Remediator ⇄ Risk-reviewer | Group-chat: propose vs challenge the fix | proposes action |
| 6 | 05 | Approver | Mandatory HITL approval gate | **gate** |
| 6 | 05 | Executor | Perform the guarded action | acts (token-gated) |
| 6 | 05 | Validator | Confirm SLO recovery, else rollback | read-only → rollback |
| 6 | 12 | Policy/Guardrail supervisor | Route auto-approve / require-approval / block / escalate | **governs every action** |
| 7 | 06 | Router / Querier / Explainer / Summarizer | NL→KQL, explain, draft postmortem | read-only (publish gated) |

---

## 10. MCP servers used (consolidated)

| Server | Tools used | Phases | Guarded? |
|---|---|---|---|
| `telemetry-mcp` | `query_kql`, `get_service_health`, `get_dependency_latency`, `get_exceptions`, `compare_windows`, `infer_edges`, `get_instance_metrics`, `get_logs` | 1–7 (all) | no (read-only) |
| `topology-mcp` | `get_topology`, `get_topology_history`, **`update_topology`**, **`revert_topology`** | 1, 5, 6 | `update_topology` / `revert_topology` **guarded** (HITL token) |
| `ml-mcp` (local) | `score`, `list_models` | 2 (embeddings+clustering), 3 (PCA) | no (in-process local scikit-learn models) |
| `deployments-mcp` | `recent_deployments`, `deployment_diff`, **`request_rollback`** | 4, 6, 7 | `request_rollback` **guarded** (HITL token) |
| `remediation-mcp` | `restart`, `scale`, `drain` | 6 (governed action surface) | **guarded** (HITL token) |
| `notify-mcp` | `page_oncall`, `create_ticket`, `draft_teams` | 4, 6, 7 | escalation/publish (HITL on publish) |

*Every tool returns the foundation's structured envelope `{ok, data, error, evidence_ref}`, and every
destructive tool refuses to act without a valid approval token.*

---

## 11. Where the HITL gates sit (consolidated)

| Gate | Phase | Lab | Flavour | What the human decides |
|---|---|---|---|---|
| Confirm new canonical edge | 1 | 09 | **selective** | Is `checkout-api → promo-service` a real dependency? |
| Label the novel log cluster | 2 | 07 | **selective** | Real problem vs benign (also trains the model) |
| Override impact weights | 5 | 10 | **selective** | Is the business valuation right? |
| **Approve the remediation** | 6 | 05 + 12 | **mandatory, pre-action** | **Approve the guarded rollback with a token — the one irreversible step** |
| Publish the postmortem | 7 | 06 | **pre-publish** | Is the write-up correct to publish? |

**Golden rule reinforced:** the selective and pre-publish gates protect *quality*; the **mandatory
pre-action gate (Phase 6)** protects *production*. **No destructive action executes without a token**,
and the Policy/Guardrail layer (12) can **block** an action outright before a human is ever asked.

**The governance bookend (Phase 0 ↔ Phase 6):** the *same* Lab 12 policy engine should also have stood
at the **front door** — gating the 21:00 flag-flip under a change-freeze rule. It didn't, which is why
the incident was possible. The lesson for a senior room: **one consistent policy layer governs both the
change that starts an incident and the fix that ends it** — guard only the back door and you are still
exposed at the front.
Guardrails enforced in Phase 6: action allow-list · blast-radius cap · confidence threshold ·
change-freeze/rate limits · full audit (`PolicyDecision` + `RemediationAction` customEvents + OTel spans).

---

## 12. What to demo (facilitator script ≈12–15 min)

A beat sheet mapping to the seven phases. Keep the **06 assistant** open the whole time as the console.

| # | Beat (≈ time) | Show | Punchline |
|---|---|---|---|
| 0 | Setup (1m) | The topology + the SLO; "tonight is the biggest revenue night of the year." | "Checkout is the money path." |
| 0b | The flag-flip (1m) | Explain the light-switch: Flash-Deals dark-launched weeks ago, **switch flipped on at 21:00** — and that flip *should* have hit a change-freeze guardrail (Lab 12) but didn't. | "The same brake we use to approve the fix should have guarded the change." |
| 1 | T‑3h (1.5m) | 09 flags the newly-active `promo-service` edge; you confirm it. | "The map maintains itself; the human adjudicates what's new." |
| 2 | T‑0 (2m) | 07 surfaces the novel `promo.discount.timeout` cluster — no regex existed. | "It finds the *new* failure, not just thresholds it was told about." |
| 3 | T+8m (1.5m) | 14 checks promo's replicas; Verifier says "group-wide shift, not one node." | "Averages lie, peers tell the truth — and this is a regression, not a noisy node." |
| 4 | T+12m (2m) | 08 pins it to the 21:00 activation via change-aware A/B. | "The calendar check you did from memory is now a verified attribution." |
| 5 | T+15m (1.5m) | 10 puts a dollar figure on it and ranks it fix-first. | "Severity is technical; priority is business." |
| 6 | T+18m (3m) | 05 proposes rollback; **12 blocks the "scale 4×" alternative**; you approve the rollback with a token; Validator confirms recovery. | "The agent did the toil; the brakes worked; the human kept authority." |
| 7 | T+30m (1.5m) | 06 drafts the postmortem; you review before publish; note the Lab 13 drift sequel. | "Days of postmortem, done in minutes — for a human to sign off." |

**Participant discussion prompts (for an experienced room):**
1. *Why is Phase 3 (outlier) valuable even though it takes **no** action?* (It rules out a cheaper
   hypothesis and converts "some requests are slow" into "service-wide regression" — narrowing the
   search before the expensive attribution step.)
2. *Where would you set the confidence threshold in `policy.yaml` for a change-freeze night, and what
   does lowering it trade away?* (More autonomy vs more human gates — the safety dial.)
3. *The platform asked for human approval **once** (Phase 6). Was that the right number of gates —
   would you add or remove any for this client?*
4. *Should a brand-new dependency on checkout have been allowed to go live hours before the sale at all?
   If the Lab 12 change-freeze guardrail (Phase 0) had been wired to the promo tool, would this incident
   have happened — and what would the team have lost or gained by blocking the flag-flip?*

---

## 13. Combined validation checklist (definition of done)

A capstone run is "green" when the whole chain holds together — the union of the relevant per-lab §13
items, on one incident:

- [ ] **Phase 0 (12, framing):** The story states the 21:00 flag-flip was a consequential change that a
      change-freeze guardrail *should* have gated — establishing the governance bookend closed in Phase 6.
- [ ] **Phase 1 (09):** The newly-active `checkout-api → promo-service` edge is detected as drift and
      **requires HITL** before the canonical map updates; the refreshed map is served to later phases.
- [ ] **Phase 2 (07):** A **novel** log cluster (absent from the healthy baseline) is flagged on promo
      calls; HITL labeling works and confirmed patterns are remembered.
- [ ] **Phase 3 (14):** Per-instance scoring runs; the **group-wide shift is correctly *not*** labeled a
      single peer outlier, and the verdict hands forward to deploy attribution.
- [ ] **Phase 4 (08):** Change-aware A/B attributes the regression to the 21:00 activation (`9f3a1c`) with a
      significant pre/post difference; rollback is recommended (not yet executed).
- [ ] **Phase 5 (10):** Revenue-at-risk and affected-user counts are computed via topology→journey
      mapping; checkout is ranked fix-first; weight override is available via HITL.
- [ ] **Phase 6 (05+12):** The Policy/Guardrail layer **blocks** the over-blast-radius "scale 4×"
      alternative; **no action executes without a valid approval token**; the approved guarded rollback
      runs; the Validator confirms SLO recovery (and **auto-rollback + page** on failure).
- [ ] **Phase 7 (06):** A postmortem is drafted with timeline + cause + impact + action + approver, and
      **HITL gates publish**; the model-drift follow-up (Lab 13) is noted.
- [ ] **Cross-cutting:** every consequential decision/action is an **OTel span + audit `customEvent`**
      (`PolicyDecision` / `RemediationAction`); the 06 assistant's KQL is validated/read-only throughout.
- [ ] **The arc holds:** a single incident flows discover → detect → localize → attribute → prioritize →
      govern & heal → learn, with the human in control of exactly the steps that matter.

---

### Appendix A — Phase-to-lab quick map

```
(pre) Phase 0  12 Guardrail     flag-flip SHOULD be gated (bypassed)  — no agent acts
T‑3h  Phase 1  09 Topology      new edge goes live   (HITL: confirm edge)
T‑0   Phase 2  07 Log Anomaly   novel error cluster  (HITL: label cluster)
T+8m  Phase 3  14 Outlier       rule out one node    (no action — bridges to 08)
T+12m Phase 4  08 Faulty Deploy attribute to activation (gate deferred to Phase 6)
T+15m Phase 5  10 Impact        $ + fix-first        (HITL: weight override)
T+18m Phase 6  05 + 12 Heal     guarded rollback     (HITL: MANDATORY approval)
T+30m Phase 7  06 Assistant     postmortem           (HITL: pre-publish)
        ▲ 06 GenAI Assistant runs as the console across every phase ▲
```

### Appendix B — Notes for adapting the case study

- **Numbers** ($4.2M/hr, $760K/hr, 9,400 customers, p95/error-rate, deploy times) are illustrative —
  tune them to the client's real order of magnitude for maximum impact.
- **Scope dial:** to grow this into the *Full Capstone*, prepend **11 Capacity** (pre-event readiness)
  and **15 Alert Routing** (storm front-door at T‑0), and append **13 MLOps** (the drift/retrain
  epilogue Phase 7 already points to). To shrink to *Detect→Heal Core*, drop Phases 1 and 3.
- **Synthetic data and repo packaging are deliberately not specified here** — they are the next
  decision after this document is approved.
- **Canonical copy:** this case study also exists at `docs/CAPSTONE_blackfriday_promo_regression.md`.
  Keep **one** canonical copy and link the other so the spec can't drift from itself.
- **Tool-surface note:** the MCP tool names in §7/§10 are reconciled to the build-along guide
  (`phases/`) — `telemetry-mcp` exposes `get_service_health`/`compare_windows`/… (there is no single
  `get_metric`), and topology walks are reasoned over `get_topology` rather than dedicated `walk_*` MCP
  tools (the `walk_*` helpers live in `app/topology.py`).
