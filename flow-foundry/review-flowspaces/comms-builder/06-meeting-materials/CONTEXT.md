---
id: comms-builder-stage-06
title: "comms-builder · Stage 06 — Meeting Materials"
type: stage-context
stage: 6
review-intensity: light
artifact-version: "1.2"
status: living
truth-level: to-review
created: 2026-11-07
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[comms-builder]]"
  - "[[deck-stylizer]]"
  - "[[design-system-binding-template]]"
---

# comms-builder · Stage 6 — Meeting Materials (`CONTEXT.md`)

## Inputs

`work/01-framing-brief.md` (implementation event: yes), `work/02-context-sheet.md`
(window, backout timing, owning groups), `work/03-audience-map.md`
(segments that attend or validate), `work/04-comms-plan.md` (validation
tracker, key date). The operator's design-system binding
(`methodology/design-system-binding-template.md`), including its brand kit
or template, if set. Runs only on a campaign with an implementation event; otherwise
skipped and the skip recorded.

## Process

1. Draft the **run-of-show**: timed steps from start to all-clear, with the
   owning group per step, go/no-go checkpoints, and the backout decision
   time (time only, no technical steps).
2. Draft the **bridge-call agenda**: purpose, roles (lead, scribe, comms
   sender, validators by segment), checkpoint calls, how validation results
   are reported, and the all-clear or delay criteria.
3. Draft a **short deck** (opener, what is changing and when, roles,
   validation asks by segment, checkpoints, contacts) as content.
4. Once the requester approves the deck outline, style it through
   `deck-stylizer`. With a brand kit or template, the agent emits a deck
   build packet; the requester pastes it into the deck tool's assistant
   with the brand selected and saves the deck where the agent can read it.
   With no kit, the agent generates the deck from the binding's tokens, or
   the neutral default with a visible note.

`Layer-3: deck-stylizer` (staged `to-review` in
`skill-foundry/review-skills/deck-stylizer/`) for step 4; steps 1–3 inline
(one-off to this flow).

## Outputs

`work/06-meeting-pack.md` (run-of-show table, bridge agenda, deck content
outline) and `work/06-implementation-deck.pptx` when styled, with a line
naming the rung and binding used. On the brand-kit rung, the packet also
lands as `work/06-deck-packet.md`.

## Verify

Stage 6 → Stage 4 trace: every validation row in the Stage 4 tracker
appears as a checkpoint or validator role in the run-of-show or agenda, and
the run-of-show start time equals the key date in `work/04-comms-plan.md`.
When a deck was styled, `deck-stylizer`'s read-back trace also passes: the
deck's sections match the approved outline and carry no added text.
One-line result in the run's decision log.

## Review

- **Reviewer:** the requester, plus the implementation lead if different.
- **Intensity:** `light` — assembled from approved upstream content.
- **Evidence:** reviewed together with the whole pack at Stage 7.

## Data boundary

- **Handling role this stage works at:** `ceiling`.
- **Sanctioned engines for this stage:** Copilot; the deck tool's own
  assistant on the brand-kit rung, driven by the requester.
- A handoff into this stage from an engine outside this boundary is invalid —
  stop and re-route.
