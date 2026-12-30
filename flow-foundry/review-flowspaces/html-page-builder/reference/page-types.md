---
id: html-page-types
title: "html-page-builder · Page Types and Template Matching"
type: specification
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
  - "[[design-system-binding-template]]"
---

# html-page-builder · Page Types and Template Matching

The page-type manifest. Each type says which approved output it renders,
what approval to look for, and which placeholders its template may use.
This file is also the provenance card for `generic-page-template.html`,
which carries no frontmatter because its content is copied into pages.

## Naming a template

Save the template in the operator's template folder as
`<type>.page.html`, for example `exec-status.page.html`. The full rule is
in `methodology/design-system-binding-template.md` §6. The file name is the
mapping, so there is no second list to keep in step. To add a type of your
own, name a template with a new id (`<new-type>.page.html`): it can use any
placeholder under "Every type", and Stage 1 offers it alongside the types
below.

## Every type

Text placeholders:

- `{{title}}` — page title. Page brief. Required.
- `{{source}}` — source artifact, with version or date. Page brief. Required.
- `{{approved}}` — approving role and date. Page brief. Required.
- `{{audience}}` — readers. Page brief. Optional.
- `{{summary}}` — the source's own summary or opening paragraph, word for
  word. Optional.
- `{{owner}}` — the owning role or team named in the source. Optional.
- `{{fallback-note}}` — filled only on a fallback; otherwise empty.

Block placeholders:

- `{{block:body}}` — every source section that no other placeholder took,
  in source order. **Put one in every template.** Without it, sections with
  no place of their own can only be reported, not shown.

A **required** value the inputs don't hold shows as `[NEEDS INPUT: name]`.
An **optional** one shows as "Not covered in the source."

## Types

### `exec-status`

- **Renders:** the approved content set from `executive-slide-digest`
  (`work/04-approved-content.md`).
- **Approval to look for:** that flow's Stage 4 sign-off.
- **Blocks:** `{{block:status}}`, `{{block:accomplishments}}`,
  `{{block:risks}}`, `{{block:milestones}}`, `{{block:asks}}`. All optional.

### `comms-pack`

- **Renders:** the approved comms plan and messages from `comms-builder`
  (`work/04-comms-plan.md`, `work/05-drafts.md`), saved as one source.
- **Approval to look for:** that flow's Stage 7 approval.
- **Text:** `{{window}}`. Optional.
- **Blocks:** `{{block:timeline}}` (the table form),
  `{{block:touchpoints}}`, `{{block:validation}}`, `{{block:messages}}`. All
  optional.
- Not the same as the `comms-plan` template, which `comms-builder` Stage 4
  uses for its own plan page.

### `document`

- **Renders:** one approved document, such as a runbook, SOP or guide from
  `documentarian`.
- **Approval to look for:** the approved Stage 6 preview, or the page's
  completed team review.
- **Blocks:** `{{block:steps}}`, `{{block:contacts}}`. Both optional.

### `default`

- **Renders:** anything approved that fits no type above.
- **Blocks:** `{{block:body}}`.

## Fallback

A page built on `default.page.html` or the generic template fills
`{{fallback-note}}` with this sentence:

> Shown in a general page layout. There is no template for "<type>" pages
> yet.

A page built on its own type's template, or on a template the user named
for the run, leaves the note empty.
