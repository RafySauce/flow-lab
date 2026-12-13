---
id: decision-2026-12-13-deck-stylizer-skill-build
title: "Decision Log — deck-stylizer Skill Build"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-13
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related:
  - "[[deck-stylizer]]"
  - "[[sp-deck-stylizer]]"
  - "[[executive-slide-pptx-stylizer]]"
  - "[[design-system-binding-template]]"
---

# Decision Log — 2026-12-13 — deck-stylizer Skill Build

**What was decided:** build `deck-stylizer` from `sp-deck-stylizer`, add a
brand-kit slot to the design-system binding, rewire `executive-slide-digest`
Stage 5 and `comms-builder` Stage 6 to it, and mark
`executive-slide-pptx-stylizer` replaced. Staged in `review-skills/` at
`to-review`.
**By whom:** agent, on the operator's go-ahead (option "A, plus file the
HTML brief"), after a restated plan naming the starter, triage class and
outputs.
**Triage classification:** skill-primer-brief, clean path.

## Build decisions

1. **The deck tool's brand kit is applied by the user, not the agent.**
   Deck-tool brand kits (for example Microsoft 365 Copilot Brand Kits) work
   inside the deck tool's own assistant and are not documented for agents.
   So the top rung emits a deck build packet the user pastes, and the agent
   reads the deck back to trace it. Re-check if agents gain brand-kit access.
2. **Read-back trace replaces trust.** Deck assistants may add text (taglines,
   summaries). The content diff in Step 3 catches it; the skill reports, the
   user removes.
3. **Binding contract lives in methodology, not in the skill.** comms-builder
   Stages 1, 4 and 5 read the binding too (templates, timeline colors,
   voice), so a skill-local contract would be read by stages that never call
   the skill. `methodology/design-system-binding-template.md` mirrors the
   classification-binding template. New document in an existing folder;
   the operator can relocate it at review.
4. **Replaced, not deleted.** `executive-slide-pptx-stylizer` was never
   promoted; it stays with `status: replaced` so its review history stays
   readable. The operator can delete it at review.
5. **No live test yet.** Gate item 2 (on-engine live test) is open: no
   tenant access in this session. Suggested test: one portfolio outline,
   built once with a brand kit and once with the neutral default.
