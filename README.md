# SwitchProof

[![Open the live evaluation report](https://img.shields.io/badge/demo-interactive_evaluation_report-28665C)](https://khandeparkaranmol-beep.github.io/switchproof/)

A customer says, “My card has not arrived yet.” In the case study, the cheaper model selects the human-labeled intent for a missing card. The frontier model interprets it as a request for a delivery estimate. SwitchProof measures how often each model gets each kind of ticket right and estimates what a change would cost.

**[Explore the 900-ticket report](https://khandeparkaranmol-beep.github.io/switchproof/)** · [Read the case study](https://anmolkhandeparkar.com/switchproof.html)

| Strategy | Accuracy on this Banking77 sample |
| --- | ---: |
| All tickets to the frontier model | 76.3% |
| Hybrid allocation using known ticket intents | 79.2% |

The analysis assigned 46.4% of the sample to the cheaper model. At one million calls a month and the report’s default token prices, the projected annual saving is about $15,000. The calculator lets you change both assumptions.

## How to read the result

Both models classify the same tickets. The report compares their predictions with human labels, breaks errors down by intent, and shows confidence intervals for agreement. It selects and scores the allocation on the same labeled sample, using each ticket’s known intent. A production router would need to determine intent at request time and be evaluated on held-out tickets.

## Quickstart (no keys needed)

```bash
# 1. Generate a report from the bundled demo data (mock models — offline, free)
python -m switchproof --mock

# 2. See it in the app
cd web
npm install
npm run dev            # open the printed localhost URL
```

The engine writes `web/public/report.json` (what the app reads) and `SWITCH_REPORT.md`
(a shareable text summary). The React app is the product surface: a verdict hero, a **live
savings calculator** (drag monthly volume and edit prices — the dollars recompute in real
time), a per-intent routing table with confidence intervals, a cost chart, and a browsable
sample of the actual model decisions.

## Run it for real

```bash
export ANTHROPIC_API_KEY=sk-ant-...      # the frontier model (reference)
export GROQ_API_KEY=gsk_...              # the open model (candidate), via Groq

python -m switchproof.doctor             # 2-sec pre-flight: one live call per model
python -m switchproof --prepare 1000     # download + stratify a real Banking77 sample
python -m switchproof                     # evaluate for real; caches every call
cd web && npm run dev
```

Missing a key → that model runs in mock mode and the report says so. It never bluffs.
Every real prediction is cached by `(model, query)`, so an interrupted run resumes for free
and bumping the sample from 1,000 → 2,000 only pays for the new rows.

### Useful flags & knobs

| Flag / env | Effect |
|---|---|
| `--mock` | Force both models to mock (offline, deterministic, free) |
| `--prepare N` | Download + stratify an N-row Banking77 sample |
| `--limit N` | Evaluate only the first N rows |
| `--monthly-calls N` | Set the volume the savings are scaled to |
| `SP_FRONTIER_PRICE_IN/OUT`, `SP_OPEN_PRICE_IN/OUT` | Price assumptions ($/1M tokens) |
| `SP_FRONTIER_MODEL`, `SP_OPEN_MODEL` | Which models to compare |

Pricing and volume are **assumptions you set** — they scale the dollars, never the quality
verdict.

---

## What's here

```
switchproof/            the engine (self-contained Python, no heavy deps)
  data.py               Banking77 loader + stratified sampler (+ bundled mock fixture)
  runners.py            frontier (Anthropic) + open (Groq) classifiers, cached; mock mode
  evaluate.py           agreement, per-intent slices, Wilson CIs, cost, routing, verdict
  run.py / __main__.py  CLI: writes report.json + SWITCH_REPORT.md, prints a scorecard
  stats.py, config.py, cache.py   vendored helpers (Wilson, .env + pricing, durable cache)
web/                    the React app (Vite + Recharts) — the product surface
archive/verifier/       the earlier "Second Opinion" answer-verification project, kept for reference
```

## Measurement notes

- **Accuracy** compares a prediction with the human-labeled intent. **Agreement** compares the two model predictions. The report displays both.
- The all-open verdict uses the lower bound of a Wilson interval for overall agreement. For hybrid routing, each intent must meet the minimum sample count and satisfy the agreement threshold or match the frontier model’s accuracy on that intent. A low sample count is flagged in the report.
- The hybrid result uses the known intents of the same tickets used to choose the allocation. Held-out performance with predicted intents is a separate evaluation.
- Cost projections use observed token counts, the selected prices, and the assumed monthly request volume. The report identifies mock model runs.

---

_MIT licensed. The demo runs entirely offline; real mode uses your own API keys and never
transmits them anywhere but the model providers._
