---
id: decision-2026-12-13-executive-slide-digest-brand-kit-binding
title: "Decision Log — Executive Slide Digest: Stage 5 moves to deck-stylizer"
type: decision-log
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-13
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related: ["[[executive-slide-digest]]", "[[deck-stylizer]]", "[[design-system-binding-template]]"]
---

# Decision Log — 2026-12-13 — Stage 5 moves to deck-stylizer

**What was decided:** Stage 5 calls `deck-stylizer` instead of
`executive-slide-pptx-stylizer`, and styles from the operator's
design-system binding and brand kit. The "no house template" gap becomes
"no binding set", with the same visible-note mechanism. **By whom:** agent,
on the operator's go-ahead to bind both deck flows to a brand kit.
**What it affects:** `HUB.md`, `05-stylize-to-pptx/CONTEXT.md`,
`reference/pptx-minimal-default-style.md`.

- Stage 5's sanctioned engines now include the deck tool's own assistant on
  the brand-kit rung, driven by the manager. The agent never applies a kit
  itself; it emits the packet and reads the deck back.
- The trace check gains a content diff, because deck assistants may add
  text the manager did not approve.
- Review intensity stays `light`: the manager pastes a packet, and Stage 6
  remains the heavy gate.
