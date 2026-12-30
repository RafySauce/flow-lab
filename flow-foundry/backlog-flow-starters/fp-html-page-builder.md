---
id: fp-html-page-builder
title: "Flow Primer Brief — HTML Page Builder"
type: flow-primer-brief
artifact-version: "1.2"
status: living
truth-level: to-review
created: 2026-12-13
updated: 2026-12-30
owner: operator
source: human+ai
data-class: public
related: ["[[design-system-binding-template]]", "[[deck-stylizer]]", "[[comms-builder]]", "[[executive-slide-digest]]"]
---

# Flow Primer Brief — HTML Page Builder

> Intake path 1 for the flow-foundry. Filed 2026-12-13 on the operator's
> instruction, alongside the `deck-stylizer` build. **Built 2026-12-30** as
> `review-flowspaces/html-page-builder/` (to-review); this brief stays here
> as the intake record until promotion. Four method patterns below were carried in from
> a private reference implementation on the operator's explicit decision;
> no design, tokens, templates or code came with them.

## Purpose

Turn an approved output of another flow (a comms plan, an exec status
digest, a runbook summary) into a clean, self-contained HTML page in the
operator's design system, for reading in a browser or on a phone without
the source tools. Recurs whenever a flow's output needs a readable,
shareable page rather than a deck or a document.

## Trigger and cadence

A user asks for "a page", "a one-pager I can link", or "an HTML version" of
an approved flow output. Expected a few times a month, mostly at the end of
`comms-builder` and `executive-slide-digest` runs.

## Stage sketch

| # | Stage | What happens | Review intensity (est.) |
|---|---|---|---|
| 1 | Frame | Name the approved source artifact, the page type, the audience, and where the page will live. Read the design-system binding. | heavy |
| 2 | Resolve template | Match the page type to a template in the operator's template folder; with none, use the generic template and say so | light |
| 3 | Render | Fill the template from the approved content and the binding's `read` theme, as one self-contained file | light |
| 4 | Review and hand off | Trace the page against the source (nothing added or dropped), confirm it opens offline, hand it to the user to place | heavy |

## Method patterns carried in (operator decision, 2026-12-13)

1. **Execution engine, not designer.** The flow applies templates; it never
   invents a page design inline. A recurring page type without a template
   is a gap to name, not a design to improvise.
2. **Honest fallback.** When the generic template is used, the page itself
   says so in a visible note, so a fallback never passes as tailored.
3. **Self-contained output.** Inline CSS only: no CDN, no external fonts,
   no scripts, no analytics, no network calls when opened.
4. **Type-to-template manifest.** A small table in the operator's template
   folder maps page types to template files, with a `default` entry.

## Data profile

Stages 1–4 work at the source artifact's handling role (`ceiling`, inherited;
no new content sourced). Where the page will live decides whether it must
be `publishable`; Stage 1 asks, and the operator's classification binding
answers.

## Layer-3 inventory

- **Reuse:** the design-system binding
  (`methodology/design-system-binding-template.md`) for type family, colors
  and voice; the read-back trace pattern from `deck-stylizer`.
- **Gap (candidate skill brief):** `html-page-renderer` — fills a template
  from approved Markdown, applies binding tokens as CSS custom properties,
  writes one file, adds the fallback note.
- **Inline:** Stage 1 framing and Stage 4 review.

## Source-repo

Instance at `flowspaces/html-page-builder/` in the operator's source-repo.
Reads only an approved artifact from another flow's run. Writes nothing to
external systems; the user places the file.

## Non-goals

- Designing new page templates (a later template-design track, if ever).
- Publishing, hosting, or generating a site or URL.
- PDF output, and styling emails or chat posts.

## Answered (operator, 2026-12-18)

- **Where a page can live:** the employer's SharePoint viewer opens `.html`
  files cleanly and allows basic text edits, so a page can live in a
  SharePoint library. This was the question that could have stopped the
  flow; it is now worth scaffolding.
- **File writing:** the instance's Copilot agent can create files, so
  Stage 3 writes the page file itself rather than returning HTML text.
- **Templates:** the operator designs the templates and adds them to the
  template folder as `.html` files with structure and styling but no
  content. The flow fills them and never designs one (method pattern 1).
  Which page types come first is the operator's call as templates are
  added; the manifest (pattern 4) records them.

## Answered at the build (2026-12-30)

- **Fill points:** `{{name}}` for text, the rule `comms-builder` already
  uses, plus `{{block:name}}` for lists, tables and longer content
  (`methodology/design-system-binding-template.md` §6).
- **Edits after hand-off:** the page becomes the user's copy. Edits are not
  traced back; a changed source means a new run.
- **Manifest (pattern 4):** the page types are listed in the flow's
  `reference/page-types.md`, and the template's file name does the mapping.
