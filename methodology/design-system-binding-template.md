---
id: design-system-binding-template
title: "Design-System Binding — Template"
type: template
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-13
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related: ["[[deck-stylizer]]", "[[comms-builder]]", "[[executive-slide-digest]]", "[[classification-binding-template]]"]
---

# Design-System Binding — Template

This repo is neutral to visual identity. It never names your brand, your
fonts, or your colors. Your **design-system binding** supplies them. Fill a
copy of this template **in your tenancy or private workspace**, never in
this repo, and name its location in the agent's own configuration
(instructions or knowledge), so every run finds it. The binding replaces
the per-flow `design-system-binding.md` that `comms-builder` carried until
`deck-stylizer` was built.

A run reads the binding once, at the start. A missing binding is not an
error: the run says "neutral default" at its first stage and continues.

## 1. What a binding styles, and what it does not

| Output | Styled by the binding? | Why |
|---|---|---|
| Decks (`.pptx`) | Yes, fully | Presented, so they benefit most. Built through `deck-stylizer`. |
| Timeline images (Mermaid gantt) | Color roles only | Read at a glance; color carries status. |
| Wiki or plan pages | Structure and voice; color only where the page allows | Page styling is limited. |
| Work-item comments | No | Plain table and a link. |
| Emails and chat posts | Voice rules only | Recipients' clients strip styling, and the messages must read as the organization's own internal comms. |

## 2. The keys a binding fills

```yaml
design-system: <name, or "neutral-default">
brand-kit:                 # where decks get their look; see §3
  name: <the Brand Kit's name as the deck tool shows it, or empty>
  kind: <official | personal | file | none>
  template: <path to a .potx or .pptx the agent and the user can open, or empty>
template-path: <folder the agent can read for message and deck templates, or empty>
themes:
  present: <theme for decks and screen-shared frames>
  read: <theme for pages and printed handouts>
type-family: <font stack>
accent: <one color for titles and section headings>
status-colors:             # fill / text; always paired with the status word
  on-track: [<fill>, <text>]
  at-risk:  [<fill>, <text>]
  blocked:  [<fill>, <text>]
  note:     [<fill>, <text>]
timeline-colors:           # fill / border / text per role
  upcoming:   [<fill>, <border>, <text>]
  sent:       [<fill>, <border>, <text>]
  validating: [<fill>, <border>, <text>]
  key-window: [<fill>, <border>, <text>]
status-words: [On track, At risk, Blocked, Note]
voice-rules:               # short list applied to every draft, page and slide
  - <rule>
```

Every text-on-fill pair must hold 4.5:1 contrast. Colors that must be told
apart differ in lightness, not hue alone. A value that fails is reported
and replaced with the neutral default for that role, never used silently.

## 3. Brand kit kinds

| `kind` | What it is | How a deck gets built (see `deck-stylizer`) |
|---|---|---|
| `official` | An organization-owned brand kit governed by brand managers in the deck tool (for example a Microsoft 365 Copilot Brand Kit) | Brand-kit rung: the flow hands the user a deck build packet; the user builds the deck in the deck tool with the kit selected |
| `personal` | A kit the user owns in the same tool; not an organizational endorsement | Same as `official`. The run names the kit as personal on the title slide note |
| `file` | A `.potx` or `.pptx` template with sample slides, no kit | Template rung: same packet, with the template opened first |
| `none` | Nothing set | Token rung if the agent can create files, else the neutral default |

Which kind may style which audience's material is the operator's call, and
it belongs in the binding as a voice rule or a note, not in a flow.

## 4. Neutral default (what this repo ships)

```yaml
design-system: neutral-default
brand-kit: { name: "", kind: none, template: "" }
template-path: ""
themes: { present: light, read: light }
type-family: "Calibri, Arial, sans-serif"
accent: "#2C5282"
status-colors:
  on-track: ["#15803D", "#ffffff"]
  at-risk:  ["#B45309", "#ffffff"]
  blocked:  ["#B91C1C", "#ffffff"]
  note:     ["#e6f0fa", "#111827"]
timeline-colors:
  upcoming:   ["#ffffff", "#6b7280", "#111827"]
  sent:       ["#e3efe5", "#2e6b3a", "#111827"]
  validating: ["#e6f0fa", "#1f5f8b", "#111827"]
  key-window: ["#fdeee6", "#b4441e", "#111827"]
status-words: [On track, At risk, Blocked, Note]
voice-rules:
  - Lead with the answer or the action.
  - Sentence case; no hype words; no emoji.
  - One ask per message, with a date.
  - Every date carries a timezone when a time is given.
```

## 5. Rules

- A binding is instance configuration, never committed to this public repo.
- When `template-path` is set, its templates win over a flow's default
  message templates for every touchpoint kind they cover.
- When `brand-kit.template` is set, it wins over the token values for decks;
  the tokens still drive timelines and pages.
- Logos, wordmarks and imagery come only from the brand kit or template.
  A flow never draws, fetches or approximates a logo.
