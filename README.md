# TRINE — A Multi-Agent Accountability Ledger

TRINE is an interactive demo built to accompany my MSc dissertation on real-time
accountability frameworks for multi-agent AI systems in financial domains
(University of Edinburgh, Data and AI Ethics).

Rather than treating "the system" as the unit of governance, my thesis argues
that accountability requirements should be mapped to individual **agent roles**,
since different roles carry structurally different risk profiles. This demo
visualises that idea in miniature: a four-agent loan-underwriting pipeline
(Intake → Risk Scoring → Compliance/Bias Check → Final Decision) where each
agent must produce a decision, a rationale, a confidence level, and a flag if
its own output is uncertain or contestable. A rule layer, external to the
agents themselves, then audits each output and stamps it "verified" or
"flagged" — so accountability is enforced from *outside* the decision-makers,
not self-reported by them.

**Live demo:** [add your GitHub Pages link here once deployed]

## What it shows

- A live pipeline visualisation with four agents in sequence
- A running audit ledger stamping each decision as verified or flagged
- Three scenarios, including two edge cases specifically designed to trip the
  accountability layer (a geographic-proxy bias risk, and a thin-file
  uncertainty case)

## Two ways to run it

**Demo mode (default)** replays real, pre-recorded outputs from actual runs of
this pipeline, so the site works instantly for anyone viewing it — no API key
required.

**Live mode** lets you paste your own Anthropic API key and run the pipeline
for real, calling the Claude API directly from your browser. Your key is held
only in memory for that browser tab — it is never stored, logged, or sent
anywhere except directly to Anthropic's API — and it's cleared the moment you
refresh the page.

## Tech stack

Single-file vanilla HTML/CSS/JS — no build step, no dependencies. Live mode
calls the Anthropic Messages API directly from the browser.

## Status

This is a first working draft. Planned next steps include mapping the agents
onto my dissertation's actual TRINE trait taxonomy (Traceability,
Reversibility, Independence, Network scope, Exposure) rather than the current
generic accountability rules, and adding a framework-rationale panel
explaining why each flagging threshold exists.

## Author

Built by Francesca Beaumont as a companion artefact to my dissertation, and as
an ongoing portfolio piece.
