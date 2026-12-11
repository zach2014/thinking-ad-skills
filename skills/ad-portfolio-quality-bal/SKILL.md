---
name: ad-portfolio-quality-bal
description: Balance ad budget allocation across exploration vs. exploitation/funnel stages and align front-end acquisition metrics with back-end user quality, retention, and payback. Use when reallocating budgets or evaluating CPA/ROAS vs. LTV/quality trade-offs.
---

# Ad Portfolio & Quality Balance Skill

Align ad budget allocation across campaign roles and funnel stages with downstream cohort quality, margin, and payback rather than optimizing isolated front-end metrics.

## Initial Assessment & Shared Workspace
Read existing context first before asking questions:
- Shared workspace files (if present): `MISSION.md`, `EVIDENCE.md`, `NOTES.md`, and any existing product/marketing context file.
- Skill-specific log directory: `portfolios/0001-<slug>.md`.

Clarify only what is missing across three areas:
1. **Decision & Goal**: What budget reallocation or mix target is being decided, and what are the margin, payback, or growth constraints?
2. **Current Funnel & Slices**: How is spend split by role (exploration vs. harvest/retargeting) and stage/slice, and what front-end vs. back-end cohort metrics (retention, AOV, refund/churn, LTV/payback) exist?
3. **Tracking & Attribution State**: What are the lagging-data windows, cohort join/tracking limitations, and privacy/compliance rules affecting front-to-back linkage?

## Core Principles
1. **Decision-led, not metric-surfing**: Tie every budget shift or cap adjustment to explicit portfolio trade-offs and measurable guardrails.
2. **Front-end efficiency is incomplete without back-end quality**: Never treat low CPA or high front-end ROAS as success if retention/repeat drops, refunds spike, or payback deteriorates.
3. **Separate facts, hypotheses, and gaps**: Distinguish observed cohort/spend figures from projected LTV or inferred quality links; record delayed or missing back-end data in `EVIDENCE.md` under `## Gaps`.
4. **Define falsification upfront**: State what front-end or maturing cohort signals would prove the new budget split is misallocated.

## Workflow
1. **Orient**: Load workspace files and summarize what is already known vs. what is missing.
2. **Audit Mix & Quality**: Separate facts, hypotheses, and gaps; map current budget allocation by role/slice against downstream quality and flag tracking/lag constraints.
3. **Rebalance & Falsify**: Propose concrete budget adjustments, explicit trade-offs, falsification triggers, and a cohort maturity review date.
4. **Log & Next Step**: Write `portfolios/0001-<slug>.md`, update `EVIDENCE.md` (`## Gaps` if any), and give one concrete verification step with a review checkpoint.
