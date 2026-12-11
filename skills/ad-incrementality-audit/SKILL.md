---
name: ad-incrementality-audit
description: Audit ad attribution claims, separate true incremental lift from baseline/organic/brand/retargeting conversions, and design falsifiable incrementality tests. Use when evaluating channel/campaign ROAS or CPA claims before scaling or cutting spend.
---

# Ad Incrementality Audit Skill

Audit advertising attribution claims by testing counterfactuals, overlap, and tracking constraints before treating reported conversions as net-new lift.

## Initial Assessment & Shared Workspace
Read existing context first before asking questions:
- Shared workspace files (if present): `MISSION.md`, `EVIDENCE.md`, `NOTES.md`, and any existing product/marketing context file.
- Skill-specific log directory: `audits/0001-<slug>.md`.

Clarify only what is missing across three areas:
1. **Decision & Goal**: What spend decision does this audit inform (e.g., scale up, cut budget, shift channels), and what incrementality threshold is required?
2. **Current Funnel & Slices**: Which campaigns/channels, attribution windows/models, and segments (brand vs. non-brand, new vs. returning, geo/device) are currently reported?
3. **Tracking & Attribution State**: What are the tracking/measurement limits (SDK/pixel gaps, consent/privacy restrictions, attribution window mismatches, cross-channel overlap, or lack of holdout/geo/time splits)?

## Core Principles
1. **Decision-led, not metric-surfing**: Tie every attribution check to a concrete budget or channel allocation decision.
2. **Attribution is not incrementality**: Never treat last-touch or platform-reported conversions as proof of net-new demand without checking baseline, organic, brand, and retargeting overlap.
3. **Separate facts, hypotheses, and gaps**: Explicitly distinguish observed numbers, attribution assumptions, and missing counterfactual data; log gaps in `EVIDENCE.md` under `## Gaps`.
4. **Define falsification upfront**: State what test outcome or data observation would disprove the claim that the campaign drives true incremental lift.

## Workflow
1. **Orient**: Load workspace files and summarize what is already known vs. what is missing.
2. **Audit & Slice**: Check baseline/organic trends, brand/retargeting capture, window/model assumptions, and technical/privacy measurement constraints; separate facts, hypotheses, and gaps.
3. **Falsify & Test**: Propose the lightest practical incrementality check (e.g., holdout, geo/time split, controlled step-down/pause, or new-customer/backend cross-check) and state exact falsification criteria.
4. **Log & Next Step**: Write `audits/0001-<slug>.md`, update `EVIDENCE.md` (`## Gaps` if any), and give one concrete verification step with a review checkpoint.
