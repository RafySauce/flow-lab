---
id: decision-2026-12-12-ai-refinement-retire-hybrid-clipping
title: "Decision Log — Retire the Hybrid Clipping (ai-refinement)"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-12
updated: 2026-12-12
owner: operator
source: human+ai
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[ai-refinement-rules]]"
  - "[[ai-refinement-hybrid]]"
  - "[[work-item-schemas]]"
---

# Decision Log — 2026-12-12 — Retire the Hybrid Clipping

**What was decided:** `reference/ai-refinement-hybrid.md` stops being a
clipping. Its live content (guardrails, persona, field definitions,
finishing rules, triggers and the twelve house amendments, which keep their
names) moves to a new house-authored `reference/ai-refinement-rules.md`
(1.0). The clipping's source text is dropped. That includes its two source
schemas, now owned only by `work-item-schemas.md` (1.10, the single schema
authority), and its one-field-at-a-time cadence, which maturity paths had
already superseded. The old file becomes a short stub (2.0,
`status: replaced`, `superseded-by: ai-refinement-rules`). Its last full
text is version 1.10 in git history. **By whom:** the operator, choosing
"Retire the clipping in a later PR" on 2026-12-12.

**Why:** the clipping wrapper was there so the file could be diffed against
an external source document that the flow no longer tracks. It kept a
"clipping wins on divergence" rule, a stale schema copy, and a cadence that
contradicted maturity paths, all inside the runtime path.

**What it affects:** citations in the HUB (1.29, so the provenance label is
now `refine-ai-flow-v1.29`), Stages 01 to 06, four reference files, five
produced skills and `export-log`. Each gets a version bump, and verified
files drop to `to-review`. Changelog entries that cite the old file are
left as they were, as history.

**Not done:** `jira-commit` is at about 36k characters, so the
`refine-scaffolded-item` rule from maturity paths still lives only in Stage
06 step 4a, WR-11 and the commit packet. Fitting it into the skill means
trimming the skill first. Not run on-engine.
