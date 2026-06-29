# Facilitator Speaking Script — Black Friday Promo-Regression AIOps Capstone

> This is a **presenter's script** — what you actually *say* in front of participants, with
> stage directions in `[brackets]`. Speak the lines in your own voice; the bracketed bits are
> what to click, show, or ask. Companion docs: [ARCHITECTURE.md](ARCHITECTURE.md) and the
> design spec under `capstone-blackfriday/`.
>
> **Legend:** `[SHOW …]` open/point at a screen · `[CLICK …]` do the action · `[PAUSE]` let it
> land · `[ASK]` question to the room · `[RUN …]` a terminal command · `[SAY]` is implied for
> everything else.

---

## 0. Before participants arrive (setup checklist)

`[Do this 10 minutes before, leave it running]`

```powershell
uv run python -m app.incident --fault promo_regression --fast-forward   # wait ~90s
uv run python -m app.ml.log_embeddings.train_local
uv run python -m app.ml.peer_pca.train_local
uv run python -m app.mcp.serve_mcp        # leave running in its own terminal
uv run python -m app.ui.shell.app         # console at http://127.0.0.1:5000
```

`[Open the browser to http://127.0.0.1:5000 and have the terminal with serve_mcp visible. Have a second terminal ready.]`

---

## 1. Open — tell the story (≈3 min)

> "Let me take you to a specific moment. It's Black Friday. The clock says **23:57** — three
> minutes before the big Doorbuster sale goes live. You're the on-call engineer for Contoso
> Retail, a big online store.
>
> Earlier this evening, at **9 PM**, the merchandising team flipped on a feature flag called
> **Flash-Deals**. That flag quietly switched on a brand-new service — `promo-service` — and
> now your checkout calls it on *every single cart*. All evening it looked fine. Light traffic.
> Nobody thought twice.
>
> `[PAUSE]`
>
> Then midnight hits. The crowd pours in. And that little promo service — which was *never*
> load-tested at this scale — falls over. Checkout starts to spin. Then fail. And here's the
> thing about checkout: it *is* the money. At peak this company makes about **four point two
> million dollars an hour**. Right now, almost one in five checkouts is dying."
>
> `[SHOW the console — point at the incident card]`
>
> "This is what your screen looks like. checkout-api: p95 latency over a second — the limit is
> 800 milliseconds. Error rate well over the 1% line. That red card is the night going wrong."
>
> `[ASK]` "So — what do you do first?"

`[Let two or three people answer. They'll say "check dashboards", "page the team", "look at recent changes". That's exactly the trap — lead into the next section.]`

---

## 2. How we do this *today* (≈3 min)

> "Here's how this usually goes. The alerts don't fire as one incident — they fire as a *storm*.
> Three different teams get paged, and none of them knows yet that it's all one problem. Somebody
> opens a war-room bridge. Everybody fans out across dashboards. Twenty minutes in, somebody
> finally *remembers* — 'wait, didn't we flip a flag at 9 PM?' Now you're guessing: do we scale?
> Roll back? Restart? You pick one under pressure, run it by hand, and eyeball whether it helped.
>
> `[PAUSE]`
>
> In a good shop that's about **25 minutes just to agree on the cause**, and the better part of
> an hour to actually resolve. At four million an hour, with a chunk of checkouts failing —
> that's **north of half a million dollars** out the door. And the postmortem? That gets written
> three days later, from memory.
>
> The questions we're answering aren't even hard ones: *What broke? What changed? Who's hurt?
> What do we do? Is it safe?* The problem is doing all of that, serially, by hand, on the busiest
> night of the year — and not letting a bot do something catastrophic at 2 AM on a hunch."

---

## 3. The shift — what we built (≈4 min)

> "So here's the idea we're going to walk through. We did **not** build seven clever demos and
> staple them together. We built **one application** that reasons across the *whole* incident.
> Seven capabilities take turns on the same incident. Each one hands what it learned to the next.
> And a human stays in control of exactly the steps that matter — no more, no less.
>
> `[Count these on your fingers, fast — it's the trailer for the whole session]`
>
> "Watch the relay: topology notices a service it's never seen called. Log anomaly finds an error
> nobody wrote a rule for. The outlier check rules out 'one bad machine' and says no — the *whole*
> service regressed. Deploy attribution pins it to that 9 PM flag flip. Impact analysis puts
> *dollars* on it and says fix checkout first. Then self-healing proposes the safest fix — and the
> guardrails *block* the dangerous one on their own — you approve the rollback with a one-time
> token, and a validator confirms it actually recovered. Finally the assistant writes the
> postmortem for you.
>
> `[PAUSE]`
>
> "That's about **55 minutes of war room compressed into single-digit minutes** — with evidence at
> every step, brakes on the dangerous parts, and *one* human decision.
>
> Three things I want you to hold onto all day:
> **One — evidence, not vibes.** Every claim cites a real query, a deploy record, or a model score.
> You'll see it in the trace.
> **Two — the human is in the loop where it counts.** Read-only diagnosis doesn't need a gate. The
> one irreversible action does.
> **Three — the guard is a *pattern*.** A one-time, human-minted token is the only thing that lets
> any destructive tool act. Same mechanism everywhere."

`[Transition]` "Let's watch it actually happen — one capability at a time."

---

## 4. Phase by phase

> For each phase: a one-line setup, run it, narrate while it thinks, deliver the punchline, then
> the "prove it reasons" beat and a question to the room. You can run each phase's own page, or do
> the whole thing from `/capstone` — your call. The script below is per-phase.

### Phase 1 · Topology — "a guest nobody invited"

> "First question: is something being called that we've never seen before?"
>
> `[CLICK Run on the topology view]`
>
> "Three little agents are working here. One *discovers* the live connections from telemetry.
> One *verifies* them — throws out the noise. And one *diffs* what's live against the official map
> we have on file."
>
> `[When the new edge appears]`
>
> "There it is — `checkout-api → promo-service`. A brand-new dependency that isn't on our map.
> That's the 9 PM flag flip showing up as a *connection*. Notice it's asking *me* to confirm it —
> the agents don't get to edit the official map. I confirm, and only then a one-time token is
> minted and the map versions forward."
>
> `[CLICK Confirm]`
>
> **Punchline:** "The map maintains itself — but *you* decide what's real."
>
> `[ASK]` "Why do we want a human in *this* loop specifically?"

### Phase 2 · Log Anomaly — "an error nobody wrote a rule for" (first ML)

> "Now — is there a failure in the logs that no regex was ever written to catch?"
>
> `[CLICK Run on the log-anomaly view]`
>
> "This one uses a *model* — trained locally, on what *healthy* logs look like. It's reading the
> promo-service logs from the bad window and asking: how far is each line from anything we've seen
> when things were fine?"
>
> `[When the novel cluster appears]`
>
> "And here's our culprit signature — `promo.discount.timeout`. Completely absent from the healthy
> baseline, and now spiking about six times over. The model didn't match a threshold we gave it —
> it *measured distance from normal*. That's why this one needs ML and topology didn't."
>
> `[CLICK the Real label]`
>
> **Punchline:** "It found a *new* kind of failure — not one we told it to look for."
>
> `[Prove it]` "Watch this. `[RUN: app.incident --variant benign_log]` Now there's *also* a new
> line — `promo.cache.miss` — but it's harmless. The model still surfaces it as new, but with no
> spike and no impact, *I* label it benign and it gets suppressed next time. The model flags
> anything new; the rate and the human decide what *matters*."

### Phase 3 · Outlier — "one bad machine, or the whole service?" (second ML)

> "Before we blame anything big, let's rule out the cheap explanation: is this just one bad replica?"
>
> `[CLICK Run on the outlier view]`
>
> "Different model here — it learned what a *healthy peer group* looks like, and now it scores every
> promo replica against that."
>
> `[When the bars come up — all elevated together]`
>
> "Look at the bars. They're *all* up, by about the same amount. None of them towers over the others.
> So this is **not** one sick machine you can just drain — the *whole service* shifted together.
> That's a regression. And notice — this phase takes **no action**."
>
> **Punchline:** "The phase that changed nothing — and that's the point. It just turned 'some
> requests are slow' into 'the whole service regressed.' That's what tells us where to look next:
> *who changed promo?*"
>
> `[Prove it]` "If I inject a genuinely hot replica `[--variant hot_replica]`, one bar towers, and
> the same agents flip their verdict to 'true peer outlier' and offer to drain just that node.
> Same agents, opposite call."
>
> `[ASK]` "Why is a phase that takes *no* action still worth its place?"

### Phase 4 · Faulty Deploy — "what changed at 9 PM?"

> "Okay — the whole service regressed. *What changed?*"
>
> `[CLICK Run on the faulty-deploy view]`
>
> "It's doing a before-and-after, split exactly at the 9 PM activation. And it's smart about one
> thing: the *binary* shipped weeks ago — but the binary isn't what broke. The **activation** at
> 9 PM is the release that actually matters."
>
> `[When the attribution lands]`
>
> "There: pinned to `flash-deals-flag-on`, build `9f3a1c`. p95 jumped, errors jumped, right at the
> line. Recommendation: roll it back. But notice — it does *not* roll back. It just recommends. The
> action is saved for later, so we only ask you once."
>
> **Punchline:** "That calendar-check you used to do from memory? It's now *verified attribution*."
>
> `[Prove it]` "And the restraint matters: `[--variant not_deploy]` if the slowdown is a gradual
> drift that *doesn't* line up with the activation, the agent **refuses to blame the deploy**. The
> fact that it won't cry wolf is what makes it worth acting on."

### Phase 5 · Impact — "how much does this matter?"

> "We know the cause. Now: how *much* does it matter, and what do we fix *first*?"
>
> `[CLICK Run on the impact view]`
>
> "Two problems are happening at once — the checkout failures, and a cosmetic glitch on inventory
> product images. The agents price each one through a business value map *you* control."
>
> `[When the ranking appears]`
>
> "Checkout: hundreds of thousands of dollars an hour at risk — ranked **fix first**. The inventory
> glitch? It actually has *more* affected users — but it's **zero dollars**, because it's cosmetic.
> Severity is technical; *priority* is business."
>
> `[Optional — drag a weight slider]` "And priority is a *knob your leadership owns*. Watch — if I
> drop checkout's weight, the ranking reorders. The agents priced exactly what we told them to value."
>
> **Punchline:** "The 'fix-first' answer isn't baked into the agent. It's a business decision you can
> change."

### Phase 6 · Self-Heal + Guardrails — the moment that matters

> "This is the one. Everything so far was read-only diagnosis. Now we're about to touch production —
> and *this* is where all the safety lives."
>
> `[CLICK Run / Propose fix on the self-healing view]`
>
> "Two agents are debating. The Remediator proposes the *least-invasive* fix — just roll the flag
> back, one service. The Risk-reviewer pushes the blunt alternative — 'scale promo 4× across the
> fleet.' They argue it out and converge on the rollback."
>
> `[When the policy decisions appear — point at them]`
>
> "Now look at the brakes. The 'scale 4×' option? **BLOCKED** — automatically — because its blast
> radius is too big. Nobody told it to block that in the moment; the *policy* did, on its own. And
> the rollback is routed to **require approval** — it will not run on its own."
>
> `[PAUSE — this is the centerpiece, let it sit]`
>
> "Here's the part that makes this whole thing acceptable. Nothing happens until *I* approve. And
> when I do —"
>
> `[CLICK Approve & execute]`
>
> "— a *one-time token* is minted, and *that token*, not the agent, is what lets the rollback run.
> Then a Validator watches the SLO recover before it calls this resolved."
>
> `[While it validates — this takes a minute or two]` "It's polling live telemetry now, waiting to
> see p95 come back under 800ms and errors under 1%. If it *didn't* recover, it would auto-page
> on-call."
>
> `[When it shows recovered]`
>
> **Punchline:** "Say this slowly: *The agent did the toil and proposed the safest fix. The
> guardrails refused the dangerous shortcut on their own. The human held authority on the one
> irreversible step — and a one-time token, not the agent, did the write. Then the Validator proved
> it actually worked.* **That** is what lets a leadership team say yes to autonomy."
>
> `[Prove the brakes — two quick ones]`
> "One: `[show calling request_rollback with a bogus token]` — refused, 'missing or invalid token.'
> No token, no action, ever. Two: `[/governance console]` — re-evaluate 'scale 4×' → block;
> re-evaluate the rollback at low confidence → it forces approval. Edit the policy file and the
> routes change live."
>
> `[ASK]` "The platform just refused its *own* most powerful option. Would you want that? And where
> would *you* set the confidence threshold on a change-freeze night?"

### Phase 7 · Assistant + Postmortem — "explain the night, in English"

> "Last one. Can anyone — not just the on-call expert — understand this night in plain English? And
> can we capture it before everyone goes back to the sale?"
>
> `[SHOW the assistant box; click a suggested-question chip, or type]`
>
> "I'll ask it in plain English: 'show checkout error rate and p95 in the last 15 minutes.' Watch —
> it shows me the *exact* query it ran. Nothing it tells me is a black box."
>
> `[CLICK Draft the postmortem]`
>
> "And now it writes the postmortem *for* me — from the whole chain. Timeline from the 9 PM
> activation to recovery, root cause, the dollars, the action and who approved it, and follow-ups.
> I review, and *I* publish — it doesn't publish on its own."
>
> **Punchline:** "Days of postmortem work, in minutes — and it showed its KQL every time."
>
> `[Prove the guardrail — this one always gets a reaction]` "Watch what happens if I ask it
> something dangerous: 'delete the requests table.' `[do it]` — **refused**. It's read-only, every
> time. The narrator is *not* a back door."

---

## 5. The whole story, end to end (the finale — ≈15 min)

> "We've seen the seven pieces. Now let's watch them play as *one* incident, the way it'd actually
> run."
>
> `[CLICK Investigate on the console — or open /capstone. Then CLICK Reset, then Run the full story.]`
>
> "I'm kicking off the whole chain. Watch two things: the checklist lighting up phase by phase on the
> left, and the live reasoning streaming on the right. This is the application *thinking* — and it'll
> stop and wait for me at exactly one place."
>
> `[While it runs — narrate the relay as each lights up]` "Topology… the novel error… group-wide, not
> a node… pinned to the activation… checkout fix-first…"
>
> `[When it pauses at the gate]`
>
> "And — it stopped. Right here. 'Scale 4×' is blocked, the rollback is waiting for me. *One* human
> decision in the entire incident."
>
> `[CLICK Approve]` "Token minted, rollback runs, validator confirms recovery, postmortem published.
> And there's the whole night, end to end, in `incident_state`."
>
> `[The closing move — swap the root cause]`
>
> "One last thing, because I don't want you to think this is scripted. Let me change the incident
> itself. `[RUN: --variant not_deploy, then Run the full story again]` Now the slowdown *isn't* tied
> to the deploy — and watch: the attribution phase **declines to blame it**, and the downstream
> recommendation changes with it. The whole pipeline followed the *evidence*, not a script."
>
> **Closing line:** "Seven capabilities. One incident. One human decision. We didn't wire seven demos
> together — we built an application that reasons across the whole incident, hands findings from phase
> to phase, and keeps a person on the only step that touches production. Change the incident, and it
> adapts. *That's* the reference you can point at your own platform."

---

## 6. When someone asks… (have these ready)

> **"Isn't the LLM just guessing?"**
> "No — and that's the point of the trace. Every claim is backed by a real query, a deploy record, or
> a model score. You can see every tool call it made."
>
> **"Why is there ML in only two of the seven phases?"**
> "Because only two genuinely need it — finding *new* log patterns, and spotting a replica that's left
> its peer group. The rest is reasoning and retrieval over evidence. We didn't add ML for decoration."
>
> **"Only one approval in the whole incident — isn't that risky?"**
> "It's the opposite. Read-only diagnosis can't hurt you, so it needs no gate. There's exactly one
> irreversible step — the rollback — and *that's* the one we gate, with a one-time token. Fewer gates,
> placed precisely, is the safety design."
>
> **"Would this work on *our* systems?"**
> "If your services emit requests and dependencies to App Insights, yes. What you'd adapt is three
> things: the topology, the business value map, and the policy file. The capabilities don't change."

---

## 7. Things that'll bite you live (rehearse these)

- Generate the incident **once** per session and demo within ~10 minutes — stale windows blur the
  before/after.
- Give App Insights **1–3 minutes** to ingest before your first query.
- If agents throw a 401, you forgot the **Cognitive Services OpenAI User** role on the OpenAI resource.
- **Re-train the two local models** after any fresh incident generation, or Phases 2 and 3 misread.
- After you click **Approve** in Phase 6, there's a **1–2 minute pause** while the Validator waits for
  recovery — say "it's watching the SLO come back" so the silence isn't awkward.
- For a clean full run, hit **Reset** on `/capstone` first (it clears findings + the canonical map),
  then regenerate the incident.
- Keep `serve_mcp` running the whole session; you only restart it if you change an MCP server file.

---

## 8. How you know you nailed it (definition of done)

By the end of one clean run, the room has seen: the new edge detected and *you* confirmed it; a novel
error found with no regex; the "whole service, not one node" call; the regression pinned to the 9 PM
activation; checkout ranked fix-first in dollars; the policy layer **block "scale 4×" on its own**;
**nothing execute without your token**; the validator confirm recovery; and the postmortem written and
gated before publish — with every step recorded as evidence. That's the §13 checklist in
`capstone-blackfriday/CAPSTONE_blackfriday_promo_regression.md`, green on one run.
