---
name: ad-second-order-sim
description: Evaluate second-order effects, auction/algorithm dynamics, and baseline/market context before or after changing ad budgets, bids, targeting, or promotions. Use prior to scaling spend, shifting bids/targeting, or launching promos.
---

# Ad Second-Order & Context Simulator Skill

Evaluate proposed or recent ad changes against historical baselines, external/market context, and second-order downstream effects before locking in scale or rule changes.

## Initial Assessment & Shared Workspace
Read existing context first before asking questions:
- Shared workspace files (if present): `MISSION.md`, `EVIDENCE.md`, `NOTES.md`, and any existing product/marketing context file.
- Skill-specific log directory: `simulations/0001-<slug>.md`.

Clarify only what is missing across three areas:
1. **Decision & Goal**: What budget, bid, targeting, creative, or promo change is planned or underway, and what outcome/horizon is being evaluated?
2. **Current Funnel & Slices**: What are the current baselines, key stage/slice metrics, and recent historical comparisons?
3. **Tracking & Attribution State**: What external factors (seasonality, promos, competitor shifts, inventory limits) and measurement lags/constraints (delayed conversions, attribution shifts, compliance rules) affect observation?

## Core Principles
1. **Decision-led, not metric-surfing**: Anchor every scenario on a concrete action decision and explicit guardrails.
2. **Context before attribution**: Check seasonality, promos, inventory, and category shifts against baseline before attributing movement to the ad change.
3. **Trace second-order effects**: Map immediate effects and downstream consequences across learning stability, auction pressure, user/cohort quality, and future demand pull-forward.
4. **Separate facts, hypotheses, and gaps**: Keep verified baseline facts distinct from second-order predictions and missing lag/market data; record gaps in `EVIDENCE.md` under `## Gaps`.
5. **Define falsification & rollback upfront**: Specify conditions that invalidate the expected upside and trigger immediate rollback or adjustment.

## Workflow
1. **Orient**: Load workspace files and summarize what is already known vs. what is missing.
2. **Context & Second-Order Pass**: Separate facts, hypotheses, and gaps; evaluate baseline/external confounders and trace second-order impacts on **delivery stability**, **audience quality**, and **downstream economics**.
3. **Falsify & Guardrail**: Define falsification criteria, guardrail metrics, and rollback triggers.
4. **Log & Next Step**: Write `simulations/0001-<slug>.md`, update `EVIDENCE.md` (`## Gaps` if any), and give one concrete verification step with a review checkpoint.
