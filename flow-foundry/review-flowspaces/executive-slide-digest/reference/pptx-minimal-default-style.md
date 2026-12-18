---
id: pptx-minimal-default-style
title: "Pptx Minimal Default Style — Executive Slide Digest"
type: template
artifact-version: "1.1"
status: living
truth-level: to-review
created: 2026-08-06
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related: ["[[executive-slide-digest]]", "[[executive-slide-shape]]", "[[deck-stylizer]]", "[[design-system-binding-template]]"]
---

# Pptx Minimal Default Style — Executive Slide Digest

The slide layout rules `deck-stylizer` (Stage 5) applies for this flow
when the operator has no design-system binding, and on the token rung when
the binding sets colors and fonts but no brand kit or template. The color
and font values below match the neutral default in
`methodology/design-system-binding-template.md` §4; when a binding is set,
its `accent`, `status-colors` and `type-family` replace them and the layout
rules stay. Deliberately generic — no employer branding — so it stays
public-safe in this repo. Maps directly onto `executive-slide-shape.md`'s
structure: one style rule per element that shape defines.

## Style rules

| Element | Rule |
|---|---|
| Title/agenda slide (portfolio scope) or lightweight title slide (single-initiative scope) | 28pt title, bold, one neutral accent color (see below); subtitle line naming the period, 14pt, italic, neutral gray (`#595959`). |
| Initiative title (`## <Initiative Name>`) | 24pt, bold, same accent color as the title slide, top of its slide. |
| Status line | 14pt, bold, prefixed with a RAG color chip — see RAG colors below — followed by the one-line why in regular weight. |
| Headline | 16pt, italic, directly under the status line, one sentence. |
| Section headings (`Key accomplishments`, `Risks / Blockers`, `Upcoming milestones`, `Ask`) | 14pt, bold, same accent color as the title, 8pt space-before / 4pt space-after. |
| Body bullets | 12pt, a single legible sans-serif body font (e.g., Calibri, Arial — pick one, don't mix), one level deep — this shape doesn't nest bullets; a nested bullet signals content that should have been split into its own initiative slide. |
| Accent color | Exactly one, used only for titles and section headings — a neutral slate blue (`#2C5282`) as the placeholder value. A binding's `accent` replaces it. |
| RAG colors | Red `#B91C1C`, Amber `#B45309`, Green `#15803D` — used only for the status chip, never as a slide background or heading color; this keeps the status signal legible without turning the deck into a traffic light. |
| Margins / layout | Standard 16:9 widescreen, 0.5 inch content margins, no footers beyond an optional slide number, bottom right. |

## Neutral-default note (required)

Whenever this default is used because no binding is set, the
stylizer adds a single text box at the bottom of the title/agenda slide (or
the lightweight title slide, for single-initiative scope): *"No design
system configured for this instance — formatted with the neutral
default."* This is not optional polish; it's
the traceability `deck-stylizer` requires (Review criterion 3) so a
reader — and Stage 6's reviewer — knows this is a placeholder format, not
the org's intended final look.

## When a binding is set

The binding's `accent`, `status-colors` and `type-family` replace the
values above; a brand kit or template replaces the whole look on the
brand-kit rung. Keep the note mechanism for any instance that has no
binding yet.
