---
id: sp-html-page-renderer
title: "Skill Primer Brief — HTML Page Renderer"
type: skill-primer-brief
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
  - "[[deck-stylizer]]"
  - "[[design-system-binding-template]]"
---

# Skill Primer Brief — HTML Page Renderer

> Filed from a Layer-3 gap in the `html-page-builder` flowspace
> (`flow-foundry/review-flowspaces/html-page-builder/`), Stage 3 (Render).
>
> **Built 2026-12-30** as `review-skills/html-page-renderer/` (to-review),
> in the same operator go-ahead as the flowspace. This brief stays here as
> the intake record until promotion.

## Purpose

Fill an operator-designed `.html` template from approved Markdown and write
one self-contained page, replacing hand-pasting text into HTML.

## Triggering intent

Fires at `html-page-builder` Stage 3 with an approved source and a resolved
template. Does not fire for page design, decks (`deck-stylizer`), emails
(`comms-drafter`), Confluence pages (`doc-drafter`), or content that nobody
has approved.

## Method sketch

- Map each source part to one placeholder; the rest goes to the body block.
- Escape text fills; allow only a short tag list in block fills.
- Apply the binding's font and accent only in a marked token block.
- Read the page back and trace it against the source.
- Guard against: rewording, dropped sections, unescaped source text, filled
  text being scanned for placeholders again.

## Inputs and data boundary

The approved source snapshot, page brief, template record and template.
Handling role `ceiling`, output `inherits`. Copilot, because the file is
created and placed in Microsoft 365.

## Demand source

`html-page-builder` Stage 3.

## Definition of done

The same source through two templates gives two pages with the same
sentences and different looks; a planted extra sentence and a planted
missing row are both caught; the page opens with the network off.
