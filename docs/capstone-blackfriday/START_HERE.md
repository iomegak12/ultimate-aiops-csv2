# START HERE — Black Friday Capstone (build it from scratch)

This folder is **self-contained**. Working through it, you build **one cumulative reference application**
that detects, diagnoses, and safely heals a Black Friday incident across **8 checkpoints**. You don't
need any file outside this folder to build it (one optional background read is noted below).

## 0) Before you touch a prompt — what you need

- **Azure OpenAI** with a **gpt-5.1** deployment, and `az login` working. *(No Azure ML — the ML phases run locally.)*
- **Python 3.12** + **`uv`** (add packages with `uv add`, not `pip install`).
- **A coding assistant** (GitHub Copilot or Claude Code) — you **paste each prompt into it**; it generates the file; you run it.
- **Microsoft Agent Framework basics** (`Agent`, `MCPStreamableHTTPTool`, `FunctionMiddleware`). Assumed from Labs 01–04.
  *Haven't done those? Read `docs/00_foundation_and_architecture.md` once — the only optional outside reading.*

## 1) Read the story first (15 min)

Open **[`CAPSTONE_blackfriday_promo_regression.md`](CAPSTONE_blackfriday_promo_regression.md)** — the
incident, the seven phases, the agents/MCP servers, where the human gate sits, and the **§13 validation
checklist** (your definition of done). Optionally skim **[`mockups/index.html`](mockups/index.html)** to
see how the console looks after each checkpoint.

## 2) Build the foundation once

Go to **`phases/phase-0-foundation/`** → read its `README.md` → run the prompts in `prompts/` **in order**
(`00 → 06`). This creates the shared `app/` package: config, topology, the composite incident, the six
MCP servers, the agent runtime + `incident_state`, and the UI shell. Stop at its `run_and_prove` checkpoint.

## 3) Add one capability per phase (build on the same app)

For **each** phase folder in order, do the same loop:

```
phase-1-topology → phase-2-log-anomaly → phase-3-outlier → phase-4-faulty-deploy
→ phase-5-impact → phase-6-self-healing → phase-7-assistant
```

In each phase: open its `README.md` → paste the prompts in `prompts/` **in order** into your assistant →
fill the phase notebook (`*_phase.ipynb`) → hit the phase's `run_and_prove` (a working demo **plus** a
"move-the-fault" variant that proves the agents reason). Each phase reads the prior phase's finding from
`incident_state` and writes its own — that hand-off is what makes it *one* app.

> **ML phases (2 & 3):** run `02_train_local` first — it trains a small scikit-learn model in seconds and
> saves it under `app/ml/.../local_model/`; `ml-mcp` scores it in-process. No endpoints, no quota.

## 4) Run the whole incident end to end

Finish with **`phases/capstone-run/`** — assemble `app/capstone.py` and play `09 → … → 06` on one
incident with the single mandatory human approval.

## 5) You're done when…

The **§13 combined checklist** (in the case study) is fully green — every checkpoint produced its signal,
the HITL gates fired, the guarded action required a token, the SLO recovered, and the postmortem drafted.

---

### Folder map

```
capstone-blackfriday/
├── START_HERE.md                          ← you are here
├── README.md                              ← overview + the 8-checkpoint map + prerequisites
├── CAPSTONE_blackfriday_promo_regression.md   ← the case study (story, design, §13 done-checklist)
├── FACILITATOR.md                         ← instructor run-of-show (optional for students)
├── .env.example   requirements.txt
├── mockups/                               ← static UI previews (open index.html)
└── phases/
    ├── phase-0-foundation/  …  phase-7-assistant/   (each: README, FACILITATOR, notebook, prompts/)
    └── capstone-run/                      ← final end-to-end assembly
```

> The `app/` directory does not exist yet — **you create it** by running the prompts. That's the point.
