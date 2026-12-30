---
id: html-page-builder-stage-03
title: "html-page-builder · Stage 03 — Render"
type: stage-context
stage: 3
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
  - "[[html-page-renderer]]"
  - "[[html-page-types]]"
---

# html-page-builder · Stage 3 — Render (`CONTEXT.md`)

## Inputs

`work/01-source.md` (the approved text, unchanged),
`work/01-page-brief.md` (title, readers, source, approval, binding values),
`work/02-template.md` (template file, placeholder list, fallback note), and
the template file itself.

## Process

Run `html-page-renderer`:

1. Map each part of the source to one placeholder.
2. Fill text placeholders as escaped text, and block placeholders with
   simple headings, paragraphs, lists and tables.
3. Set the binding's font and accent, only where the template has the
   marked token block.
4. Write one file, then trace it against the source.

If the agent can't create a file in this session, it returns the full HTML
in one fenced block for the user to save as `.html`, and says so.

`Layer-3: html-page-renderer` (staged `to-review` in
`skill-foundry/review-skills/html-page-renderer/`).

## Outputs

`work/03-page.html`, the finished page, and `work/03-render-report.md`: the
placement table (source part to placeholder), open `[NEEDS INPUT]` markers,
source parts with no place in the template, images replaced by a pointer or
table, binding values used or replaced, and the trace result.

## Verify

Stage 3 → Stage 1 trace: every heading, list item and table row in
`work/01-source.md` appears once in `work/03-page.html` or on the report's
"no place in the template" list, and no other sentence appears except the
template's fixed wording, the page brief's values and the fallback note.
One-line result in the run's decision log.

## Review

- **Reviewer:** the user who asked for the page.
- **Intensity:** `light` — constrained execution against a template.
- **Evidence:** the trace line in `work/03-render-report.md`.

## Data boundary

- **Handling role:** `ceiling` for input; output `inherits`: formatting
  only, no new content.
- **Source risk:** same as Stage 1's source.
- **Sanctioned engines for this stage:** Copilot.
- Anything `above-ceiling` halts the run: say so and ask the operator.
- A handoff into this stage from an engine outside this boundary is invalid
  — stop and re-route.
