---
name: ad-falsification-protocol
description: Counter confirmation bias in ad decisions by defining falsification criteria upfront, running pre-mortems, and separating judgment, execution, and environment errors in post-mortems. Use before committing to a thesis or when reviewing misses.
---

# Ad Falsification & Calibration Protocol Skill

Stress-test ad conclusions and campaign changes against disconfirming evidence, pre-mortems, and structured post-mortem attribution so decisions improve across cycles.

## Initial Assessment & Shared Workspace
Read existing context first before asking questions:
- Shared workspace files (if present): `MISSION.md`, `EVIDENCE.md`, `NOTES.md`, and any existing product/marketing context file.
- Skill-specific log directory: `reviews/0001-<slug>.md`.

Clarify only what is missing across three areas:
1. **Decision & Goal**: Which judgment, campaign hypothesis, or post-action result is being stress-tested or reviewed, and by what checkpoint date?
2. **Current Funnel & Slices**: What supporting and contradicting data, slice breakdowns, and change/execution logs are currently available?
3. **Tracking & Attribution State**: Are there tracking discrepancies, delayed reporting, compliance constraints, or untested alternative explanations?

## Core Principles
1. **Decision-led, not metric-surfing**: Every red-team check or post-mortem must clarify what decision or rule changes as a result.
2. **Falsification before confirmation**: Actively seek disconfirming evidence, competing explanations, and failure modes before locking in a conclusion.
3. **Separate facts, hypotheses, and gaps**: Distinguish confirmed logs/metrics from interpretive claims and missing evidence; log gaps in `EVIDENCE.md` under `## Gaps`.
4. **Classify error sources cleanly**: In post-mortems, separate **flawed judgment/thesis**, **execution failure** (setup, pacing, creative/targeting mismatch, tracking/compliance error), and **external/market shift**.

## Workflow
1. **Orient**: Load workspace files and summarize what is already known vs. what is missing.
2. **Challenge & Falsify**: Separate facts, hypotheses, and gaps; surface counter-evidence, pre-mortem failure modes, and exact conditions that would prove the thesis wrong.
3. **Calibrate or Post-Mortem**: For pre-decision checks, lock falsification criteria and review date; for reviews, separate judgment, execution, and environment causes.
4. **Log & Next Step**: Write `reviews/0001-<slug>.md`, update `EVIDENCE.md` (`## Gaps` if any), and give one concrete verification step with a review checkpoint.
