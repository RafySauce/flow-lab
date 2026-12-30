---
id: html-page-builder-stage-01
title: "html-page-builder · Stage 01 — Frame"
type: stage-context
stage: 1
review-intensity: heavy
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-30
updated: 2026-12-30
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.7"
data-class: public
related:
  - "[[html-page-builder]]"
  - "[[html-page-types]]"
---

# html-page-builder · Stage 1 — Frame (`CONTEXT.md`)

## Inputs

The user's ask in their own words, and the approved artifact it points to:
a file in another flow's `work/` folder, a page link, or pasted text. The
page-type list in `reference/page-types.md`. The operator's design-system
binding (`methodology/design-system-binding-template.md`), located from the
agent's configuration. Nothing from a prior run is assumed.

## Process

1. Restate the ask in one sentence and name the source artifact (title,
   location, version or date).
2. **Confirm approval.** Look for the approval the source flow leaves (see
   the "Approval to look for" line per type in `reference/page-types.md`).
   If there is none, ask the user whether they approve this text as it
   stands, and record their answer. A draft that nobody approves stops the
   run; route it back to its own flow.
3. **Pick the page type** from `reference/page-types.md` and say what drove
   the choice. If none fits, use `default` and record the missing type as a
   gap.
4. **Settle readers and destination.** Ask who will read the page and where
   it will live. Check through the operator's classification binding that
   the source may be shown to those readers in that place. If the page may
   leave the tenancy, the source must be `publishable`. If the check fails,
   halt and say why. With no binding, ask the user to confirm it and record
   `scheme: not bound`.
5. Read the binding. Record its name, `template-path`, `type-family` and
   `accent`, or say "neutral default" in one line.
6. Ask once whether this run should use a different template. If so, record
   it as `template-override`; it applies to this run only.

`Layer-3: inline (one-off, described above)` — human judgment.

## Outputs

`work/01-page-brief.md`: source artifact (title, location, version or
date); approval (who by role, when, and where it is recorded); page type
with its reason; page title; readers; destination; the classification check
result; binding name or "neutral default"; `template-path`;
`template-override` (or "none"). An approved snapshot of the source text is
saved beside it as `work/01-source.md`, unchanged, so later stages trace
against exactly what was approved.

## Verify

Stage 1 → Stage 4 trace: the source title and version in
`work/01-page-brief.md` equal the source named on the finished page or in
Stage 4's hand-off note, and the destination the user states at hand-off is
the one checked here. A changed destination re-runs step 4. One-line result
in the run's decision log.

## Review

- **Reviewer:** the user who asked for the page.
- **Intensity:** `heavy` — the wrong source, or the right source in the
  wrong place, can't be fixed by a clean page.
- **Evidence:** the user's confirmation of source, page type and
  destination, recorded in `work/01-page-brief.md`.

## Data boundary

- **Handling role:** `ceiling` for input; output `inherits` the source's
  class. The destination may require `publishable`.
- **Source risk:** low relative to other flows: one approved artifact, no
  search. The standard personal-data and credential screens still apply.
- **Sanctioned engines for this stage:** Copilot.
- Anything `above-ceiling` halts the run: say so, never paste it, and ask
  the operator.
- A handoff into this stage from an engine outside this boundary is invalid
  — stop and re-route.
