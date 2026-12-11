---
name: ad-funnel-slice-diag
description: Diagnose ad CPA, CTR, CVR, or ROAS shifts via stage-by-stage funnel decomposition and dimensional slice checks. Use when investigating campaign/channel performance drops or anomalies before changing bids, budgets, or creatives.
---

# Ad Funnel & Slice Diagnostic Skill

Diagnose ad anomalies by separating data/tracking constraints from true funnel bottlenecks and slice mix-shifts before recommending changes.

## Initial Assessment & Shared Workspace
Read existing context first before asking questions:
- Shared workspace files (if present): `MISSION.md`, `EVIDENCE.md`, `NOTES.md`, and any existing product/marketing context file.
- Skill-specific log directory: `diagnostics/0001-<slug>.md`.

Clarify only what is missing across three areas:
1. **Decision & Goal**: What decision does this diagnosis inform (e.g., pause, reallocate, adjust creative/landing page), and what is the target KPI/window?
2. **Current Funnel & Slices**: What stage metrics and breakdowns (channel, placement, audience/new-vs-returning, geo/device, creative) are available?
3. **Tracking & Attribution State**: Are there known event delays, tracking gaps, attribution window shifts, or privacy/data constraints?

## Core Principles
1. **Decision-led, not metric-surfing**: Tie every breakdown to a concrete diagnostic question or action.
2. **Stage first, lever second**: Isolate where users drop (`Impression -> Click -> Landing/Key Action -> Conversion -> Downstream Quality`) before blaming creatives, bids, or audiences.
3. **Check mix-shift before rate change**: Verify whether aggregate metric shifts come from segment weight changes rather than uniform rate drops.
4. **Separate facts, hypotheses, and gaps**: Never present unverified causes as facts; log missing breakdowns or tracking blind spots in `EVIDENCE.md` under `## Gaps`.
5. **Define falsification upfront**: State what data would disprove the primary bottleneck hypothesis.

## Workflow
1. **Orient**: Load workspace files and summarize what is already known vs. what is missing.
2. **Map & Slice**: Compare current vs. baseline across funnel stages and key slices; flag tracking/attribution caveats.
3. **Hypothesize & Falsify**: Rank top bottleneck hypotheses, state what would falsify the leading one, and list the fastest check to verify.
4. **Log & Next Step**: Write `diagnostics/0001-<slug>.md`, update `EVIDENCE.md` (`## Gaps` if any), and give one concrete verification step with a review checkpoint.
