# Ultimate AIOps — Black Friday Self-Healing Capstone

A hands-on, **build-it-from-prompts** capstone that teaches agentic AIOps by walking you through
**one cumulative incident**: a Black Friday promo regression at a fictional retailer that nearly
breaks checkout. You build the foundation once, then add one capability per phase onto the same
running app — detecting, diagnosing, and safely healing the incident across **8 checkpoints**, with
a human approving the single irreversible action.

> Start here: **[docs/capstone-blackfriday/START_HERE.md](docs/capstone-blackfriday/START_HERE.md)** —
> the self-contained guide to building the whole thing from scratch.

## The story

It's Black Friday at **Contoso Retail**. The night before, a `Flash-Deals` feature flag is flipped on,
activating a new `promo-service` that `checkout-api` now calls on every cart — code that only ever ran
under light staging load. At midnight the sale opens, `promo-service` saturates, and checkout starts
failing on the revenue path that earns ~$4.2M/hour at peak. The agentic platform detects it, diagnoses
it across seven capabilities, and heals it — with a human approving the one irreversible action.

## The 8 checkpoints

| # | Phase | Capability | Human gate |
|---|-------|------------|------------|
| 1 | `phase-0-foundation` | Foundation + composite incident | — |
| 2 | `phase-1-topology` | Topology & dependency drift | selective: confirm new edge |
| 3 | `phase-2-log-anomaly` | Log anomaly (novel cluster) | selective: label cluster |
| 4 | `phase-3-outlier` | Peer-group outlier | (action gate; none here) |
| 5 | `phase-4-faulty-deploy` | Faulty-deploy attribution | deferred to phase 6 |
| 6 | `phase-5-impact` | Business / user impact | selective: weight override |
| 7 | `phase-6-self-healing` | Closed-loop self-heal + guardrails | **mandatory pre-action token** |
| 8 | `phase-7-assistant` | GenAI Ops assistant + postmortem | pre-publish |
| ★ | `capstone-run` | The full incident, end-to-end | the single mandatory gate |

Each phase imports and *extends* the shared `app/` package — it never rebuilds the foundation. A small
`incident_state` hand-off object carries each phase's findings (service, window, verdict) to the next.
That hand-off is what makes this *one* app instead of eight islands.

## Prerequisites

- **Azure OpenAI** with a **gpt-5.1** deployment, and `az login` working. *(No Azure ML — the ML phases run locally.)*
- **Python 3.12** + **[`uv`](https://docs.astral.sh/uv/)** (add packages with `uv add`, not `pip install`).
- **A coding assistant** (GitHub Copilot or Claude Code) — you paste each prompt into it; it generates the file; you run it.
- **PowerShell 7+** with the Az modules and Azure CLI.

## How to use it

1. Read the story: **[docs/capstone-blackfriday/CAPSTONE_blackfriday_promo_regression.md](docs/capstone-blackfriday/CAPSTONE_blackfriday_promo_regression.md)**.
2. Build the foundation once: `docs/capstone-blackfriday/phases/phase-0-foundation/` — run its prompts in order (`00 → 06`).
3. Add one capability per phase, in order, pasting each phase's prompts into your assistant and filling its notebook.
4. Finish with `capstone-run/` — assemble `app/capstone.py` and play the whole incident end-to-end.

You're done when the case study's **§13 combined checklist** is fully green: every checkpoint produced
its signal, the HITL gates fired, the guarded action required a token, the SLO recovered, and the
postmortem drafted.

## Repository layout

```
docs/capstone-blackfriday/
├── START_HERE.md                              # build-from-scratch guide
├── CAPSTONE_blackfriday_promo_regression.md   # the case study / definition of done
├── mockups/                                   # how the console looks per checkpoint
└── phases/                                    # phase-0-foundation … phase-7-assistant, capstone-run
```

## License

Released under the [MIT License](LICENSE).
