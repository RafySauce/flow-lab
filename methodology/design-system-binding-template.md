---
id: design-system-binding-template
title: "Design-System Binding — Template"
type: template
artifact-version: "1.2"
status: living
truth-level: to-review
created: 2026-12-13
updated: 2026-12-30
owner: operator
source: human+ai
data-class: public
related: ["[[deck-stylizer]]", "[[comms-builder]]", "[[executive-slide-digest]]", "[[html-page-builder]]", "[[classification-binding-template]]"]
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
| HTML pages (`html-page-builder`) | The operator's template sets the look; font and accent only where the template marks a token block | The page is one self-contained file, filled and never designed by the flow (§6). |
| Wiki or plan pages | Structure and voice; color only where the page allows | Page styling is limited. |
| Work-item comments | No | Plain table and a link. |
| Emails and chat posts | Voice rules only, unless the operator supplies a template | Recipients' clients strip styling, and the messages must read as the organization's own internal comms. An operator template in `template-path` keeps its own layout (§6); the flow adds none. |

## 2. The keys a binding fills

```yaml
design-system: <name, or "neutral-default">
brand-kit:                 # where decks get their look; see §3
  name: <the Brand Kit's name as the deck tool shows it, or empty>
  kind: <official | personal | file | none>
  template: <path to a .potx or .pptx the agent and the user can open, or empty>
template-path: <folder the agent can read for message and page templates (§6), or empty>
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
  message templates for every touchpoint kind they cover (matching rule in
  §6). A run can name a different template or folder for that run only;
  the run override wins over `template-path`.
- When `brand-kit.template` is set, it wins over the token values for decks;
  the tokens still drive timelines and pages.
- Logos, wordmarks and imagery come only from the brand kit or template.
  A flow never draws, fetches or approximates a logo.

## 6. Template folder rule

`template-path` names one folder. The operator designs the templates; a
flow only fills them.

- **File names say what a template is for:** `<kind>.<channel>.<ext>` or
  `<kind>.<ext>`. The flow lists its kind ids (for `comms-builder`, the
  headings of `reference/default-message-templates.md`; for
  `html-page-builder`, the types in `reference/page-types.md`). `<channel>` is
  `email`, `teams` or `page`. `<ext>` is `html`, `txt` or `md`.
- **Matching, most specific first:** `<kind>.<channel>`, then `<kind>`,
  then the flow's default for that kind. A file that matches no kind is
  reported as unused, never guessed at. A message flow skips
  `*.page.html` files it has no kind for without reporting them; they
  belong to page flows.
- **Placeholders are `{{name}}`**, from the flow's placeholder list. A
  placeholder the run cannot fill from cited facts shows as
  `[NEEDS INPUT: name]`.
- **Block placeholders are `{{block:name}}`**, for `page` templates only.
  They take content of any length: headings, paragraphs, lists, tables,
  links, bold, italic and code, as plain tags with no classes or styles. The
  template styles those tags in its own CSS. Put each one on its own line
  inside a `div`, `section` or `main`, never inside a paragraph, a table or
  an attribute. `{{block:body}}` takes everything no other placeholder took.
- **Layout is the operator's.** Everything outside the placeholders is
  copied exactly. Filled text is escaped for HTML; the flow adds no
  styles, images or scripts, and no tags outside a block placeholder.
- **Safe templates only.** A template with a script, a form, or an image or
  stylesheet fetched from outside the tenancy is not used; the run reports
  it and uses the default. A `page` template must also be self-contained:
  nothing loaded from outside the file, even from inside the tenancy, so it
  opens offline. Images are embedded or left out.
- **Fallback note.** A `default.page.html` must hold `{{fallback-note}}`, so
  a page built on it can say so. Without it, the file is not used.
- **Token block (optional, `page` only).** A template that wants the
  binding's font and accent puts `--type-family` and `--accent` between
  `/* binding-tokens:start */` and `/* binding-tokens:end */`. Without the
  markers, its colors and fonts stay exactly as designed.
- **Run override.** Stage 1 of a flow may record `template-override:` (a
  file or folder) for one run. It wins over `template-path` for that run
  and is not saved to the binding.
- **Templates are read, never changed.** A flow never writes into the
  template folder.
