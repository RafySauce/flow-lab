---
id: executive-slide-digest-stage-05
title: "executive-slide-digest · Stage 05 — Stylize to .pptx"
type: stage-context
stage: 5
review-intensity: light
artifact-version: "1.2"
status: living
truth-level: to-review
created: 2026-08-06
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[executive-slide-digest]]"
  - "[[deck-stylizer]]"
  - "[[design-system-binding-template]]"
---

# executive-slide-digest · Stage 5 — Stylize to .pptx (`CONTEXT.md`)

## Inputs

Stage 4's approved content set (`work/04-approved-content.md`) — the
complete, human-approved set of initiative sections, treated as immutable
content by this stage. The operator's design-system binding
(`methodology/design-system-binding-template.md`), if one is configured,
including its brand kit or template.

## Process

Style the approved content through `deck-stylizer`, which builds on the
highest rung the binding allows and names it:

1. **Brand kit or template set:** the agent emits a deck build packet; the
   manager pastes it into the deck tool's assistant with the brand selected
   (or the template open) and saves the deck where the agent can read it.
2. **No kit, agent can create files:** the agent generates the `.pptx` from
   the binding's tokens.
3. **Nothing set:** the neutral default, with a visible note on the title
   slide, using the layout rules in `reference/pptx-minimal-default-style.md`.

Every initiative/section present in Stage 4's input must appear as its own
slide or slide group — dropping one to fit a layout is a defect, and merging
two initiatives onto one slide to save space is the same defect. A deck
tool that adds text (a tagline, a summary) is a defect too; the read-back
catches it. `Layer-3: deck-stylizer` (skill spec staged in
`skill-foundry/review-skills/deck-stylizer/`, `to-review`).

## Outputs

A **draft `.pptx`** containing every section from Stage 4's approved content
set, styled per the binding or the neutral default. Lands as
`work/05-draft.pptx`, with one line naming the rung and binding used. On the
brand-kit rung, the deck build packet also lands as `work/05-deck-packet.md`.

## Verify

A specific cross-stage trace check, run by `deck-stylizer` on the deck it
reads back: the count and identity of initiatives/sections in Stage 5's
`.pptx` must exactly match Stage 4's approved content set — same
initiatives, same order, nothing added or dropped — and no sentence appears
that Stage 4 did not approve. Result recorded as a one-line entry in the run's decision log.

## Review

- **Reviewer:** the manager.
- **Intensity:** `light` — pure formatting against an already-approved
  content set; no content judgment happens here.
- **Evidence:** the draft `.pptx` is available for the manager to skim
  before Stage 6's formal final review; no formal sign-off required at this
  boundary (that weight sits at Stage 6).

## Data boundary

- **Handling role this stage works at:** `ceiling` (inherits Stage 4's
  classification; pure formatting, no new content sourced).
- **Sanctioned engines for this stage:** Copilot (packet, token-rung
  generation, read-back) and the deck tool's own assistant, driven by the
  manager, on the brand-kit rung. Not Rovo.
- A handoff into this stage from an engine outside this boundary is invalid —
  stop and re-route.
