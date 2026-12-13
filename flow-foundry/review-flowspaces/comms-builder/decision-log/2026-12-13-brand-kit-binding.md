---
id: decision-2026-12-13-comms-builder-brand-kit-binding
title: "Decision Log — Comms Builder: brand-kit slot and deck-stylizer wiring"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-13
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related: ["[[comms-builder]]", "[[deck-stylizer]]", "[[design-system-binding-template]]"]
---

# Decision Log — 2026-12-13 — Brand-kit slot and deck-stylizer wiring

**What was decided:** the design-system binding contract leaves this flow's
`reference/` for `methodology/design-system-binding-template.md` and gains a
brand-kit slot; Stage 6 calls the now-built `deck-stylizer`. **By whom:**
agent, on the operator's go-ahead to bind both deck flows to a brand kit.
**What it affects:** `HUB.md`, Stages 1, 4 and 6, the timeline reference;
`reference/design-system-binding.md` removed.

- The contract moved to methodology, not into the skill as the 2026-11-07
  scaffold planned (§4 of that entry), because Stages 1, 4 and 5 read it
  too. Same contract, one new key block (`brand-kit`), plus `accent` and
  `status-colors` that the deck needs.
- The scaffold's public-boundary rule is unchanged: the operator's own
  design system stays in their private workspace or tenancy.
- Emails and chat posts still take voice rules only, never brand-kit
  styling.
