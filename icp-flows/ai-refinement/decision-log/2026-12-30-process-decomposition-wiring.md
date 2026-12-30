---
id: decision-2026-12-30-process-decomposition-wiring
title: "Decision Log — Wire process-decomposition into Stage 01 (ai-refinement)"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-30
updated: 2026-12-30
owner: operator
source: human+ai
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[ai-refinement-stage-01]]"
  - "[[process-decomposition]]"
  - "[[value-decomposition]]"
---

# Decision Log — 2026-12-30 — Wire process-decomposition into Stage 01

**What was decided:** Stage 01 step 7 now decides a parent's shape before
the decomposition handoff, and routes a process-shaped parent to
`process-decomposition`. **By whom:** agent, on the operator's go-ahead
for the December open-items audit gap ("let's go ahead and do those").

- **Shape test at the handoff, not a new trigger.** The decompose wording
  stays one intent. Step 7 asks whether the whole parent is a repetitive,
  procedure-driven rollout (or runbook-grounded) versus value-sliced. When
  unclear, the agent proposes a shape with a reason and the user confirms.
  This follows the line both skills already draw: whole parent process-shaped
  goes to `process-decomposition`; one technical child amid a value set stays
  with `value-decomposition`.
- **Where deployed, with a fallback.** `process-decomposition` is still
  `to-review`, so Stage 01 calls it only where the engine has it, the same
  pattern `context-harvest` uses at step 8. Without it, the run says so and
  uses `value-decomposition`'s step-5 technical-framing exception.
- **Truth-levels.** Stage 01 moves 1.23 → 1.24 and to `to-review` for the
  operator's re-gate, since its behavior changed. The HUB keeps 1.30 so the
  provenance label `refine-ai-flow-v1.30` stays stable (the 2026-12-13
  precedent); only its Stage 1 line and known-gaps entry change.
- **Not changed:** either skill's spec, the schemas, `bulk-child-creation`.
