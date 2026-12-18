---
id: comms-builder-stage-05
title: "comms-builder · Stage 05 — Draft Messages"
type: stage-context
stage: 5
review-intensity: light
artifact-version: "1.2"
status: living
truth-level: to-review
created: 2026-11-07
updated: 2026-12-18
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[comms-builder]]"
  - "[[sp-comms-drafter]]"
  - "[[default-message-templates]]"
  - "[[comms-drafter]]"
  - "[[design-system-binding-template]]"
---

# comms-builder · Stage 5 — Draft Messages (`CONTEXT.md`)

## Inputs

`work/03-audience-map.md` (segments, what changes, actions, channel,
question owner); `work/04-comms-plan.md` touchpoint rows with draft ids
(campaign) or the single touchpoint from `work/01-framing-brief.md`
(one-off); `work/02-context-sheet.md` for cited facts. Templates, first match wins: the run's
`template-override` from `work/01-framing-brief.md`; the operator's
`template-path` (binding config); `reference/default-message-templates.md`.
Matching is by file name and kind, per
`methodology/design-system-binding-template.md` §6.

## Process

1. For each (segment, touchpoint) pair, pick the matching template by
   touchpoint kind and channel (`<kind>.<channel>`, then `<kind>`, then the
   default). An operator template keeps its layout and wording; only its
   `{{placeholders}}` are filled.
2. Fill only from cited inputs: dates, windows, services, actions, contact.
   Anything the inputs lack becomes a visible `[NEEDS INPUT: …]` marker,
   never an invented fact.
3. Write subject lines that lead with the action or the date
   ("Action needed by 14 Nov: …"). Default templates stay plain text, since
   recipients' clients strip styling; an operator HTML template keeps its
   own markup, and the stage adds none. Follow the binding's voice rules if
   set.
4. For a response plan, re-apply the data rule to each draft.
5. Number each draft with its id from Stage 4 (or `D1` for a one-off).

`Layer-3: comms-drafter` (to-review,
`skill-foundry/review-skills/comms-drafter/SKILL.md`). The steps above are
its contract. The skill is also invocable standalone for a quick single
message outside this flow.

## Outputs

`work/05-drafts.md`: one block per draft — id, segment, channel, send date,
sender, subject, body — plus a list of every open `[NEEDS INPUT]` marker by
draft id, which template source and file each draft used (run override,
operator folder or default), and any template that was unused or refused.
Filled HTML drafts also land in `work/05-drafts/<id>.html` where the agent
can create files.

## Verify

Stage 5 → Stage 2 trace: every factual claim (date, window, service, action)
in a draft cites back to `work/02-context-sheet.md` or
`work/01-framing-brief.md`; for a response plan, no draft contains a field
the data rule drops. One-line result in the run's decision log.

## Review

- **Reviewer:** the requester.
- **Intensity:** `light` — template filling from fixed inputs.
- **Evidence:** drafts are available to skim; open markers are resolved at
  Stage 7.

## Data boundary

- **Handling role this stage works at:** `ceiling`.
- **Sanctioned engines for this stage:** Copilot.
- A handoff into this stage from an engine outside this boundary is invalid —
  stop and re-route.
