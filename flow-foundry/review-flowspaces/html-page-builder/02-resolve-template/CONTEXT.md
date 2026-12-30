---
id: html-page-builder-stage-02
title: "html-page-builder · Stage 02 — Resolve Template"
type: stage-context
stage: 2
review-intensity: light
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
  - "[[design-system-binding-template]]"
---

# html-page-builder · Stage 2 — Resolve Template (`CONTEXT.md`)

## Inputs

`work/01-page-brief.md`: page type, `template-path`, `template-override`.
The files in the operator's template folder, if one is set.
`reference/page-types.md` (matching and fallback) and
`reference/generic-page-template.html`.

## Process

1. **Match**, taking the first that exists: the run's `template-override`;
   `<type>.page.html`; `<type>.html`; `default.page.html`; the generic
   template. If the folder can't be read, say so in one line and use the
   generic template.
2. **Check the template is safe** against
   `methodology/design-system-binding-template.md` §6: no script, inline
   event handler, form, frame, or anything loaded from outside the file. A
   template that fails is not repaired. Report the file name and the line,
   then take the next match.
3. **List its placeholders** and compare them with the list for this page
   type in `reference/page-types.md`. Mark each one known or unknown, and
   note whether the template has `{{block:body}}`.
4. **Set the fallback note.** When the match is `default.page.html` or the
   generic template, write the note from `reference/page-types.md`,
   "Fallback". A `default.page.html` with no `{{fallback-note}}` is not
   used.
5. Tell the user in one line which template was picked and why.

`Layer-3: inline (one-off, described above)`.

## Outputs

`work/02-template.md`: template file and location; how it matched; safety
result; the placeholder list with known or unknown for each; whether
`{{block:body}}` is present; the fallback note text (or "none"); any
template refused, with the reason; any page type that needs a template of
its own.

## Verify

Stage 2 → Stage 1 trace: the template's match is for the page type
recorded in `work/01-page-brief.md`, or the fallback note is filled in. A
non-matching template with an empty note fails. One-line result in the
run's decision log.

## Review

- **Reviewer:** the user who asked for the page.
- **Intensity:** `light` — a lookup and a checklist.
- **Evidence:** the template line in `work/02-template.md`, shown to the
  user before Stage 3 starts.

## Data boundary

- **Handling role:** `ceiling` for input; output `inherits`. Templates hold
  no run content.
- **Source risk:** lowest in the flow: templates only.
- **Sanctioned engines for this stage:** Copilot.
- Anything `above-ceiling` halts that source: say so and ask the operator.
- A handoff into this stage from an engine outside this boundary is invalid
  — stop and re-route.
