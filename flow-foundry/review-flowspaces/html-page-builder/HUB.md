---
id: html-page-builder
title: "HTML Page Builder — Approved Flow Output to a Self-Contained Page"
type: flowspace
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
  - "[[fp-html-page-builder]]"
  - "[[html-page-renderer]]"
  - "[[html-page-types]]"
  - "[[design-system-binding-template]]"
  - "[[comms-builder]]"
  - "[[executive-slide-digest]]"
  - "[[documentarian]]"
---

# HTML Page Builder — Approved Flow Output to a Self-Contained Page

This flowspace turns an output another flow has already produced and a
person has already approved (a comms pack, an executive status, a runbook)
into one clean `.html` page, for people who will read it in a browser or on
a phone without the source tools. The operator designs the page templates;
the flow fills them and never designs one. It adds no content, publishes
nothing, and hands the finished file to the user to place. One run = one
page from one approved source.

Asks that belong elsewhere: a deck goes through `deck-stylizer` in
`executive-slide-digest` or `comms-builder`; an email goes through
`comms-builder` Stage 5; a Confluence page goes through `documentarian`.

## Stage Flow Diagram

```mermaid
flowchart LR
    S1["1. Frame<br/>review: heavy"]:::heavy --> S2["2. Resolve Template<br/>review: light"]:::light
    S2 --> S3["3. Render<br/>review: light"]:::gap
    S3 --> S4["4. Review &amp; Hand Off<br/>review: heavy"]:::heavy

    classDef heavy fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef light fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef gap fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

> Stage 3 carries the `gap` color because its skill, `html-page-renderer`,
> is built but not promoted. It takes its `light` color on promotion.

## Stage table

| # | Stage | Review intensity | Handling role | Sanctioned engines | Layer-3 |
|---|---|---|---|---|---|
| 1 | Frame | heavy | ceiling | Copilot | inline — human judgment |
| 2 | Resolve Template | light | ceiling | Copilot | inline — matching rule in `reference/page-types.md` |
| 3 | Render | light | ceiling (output inherits) | Copilot | `html-page-renderer` (to-review, `skill-foundry/review-skills/`) |
| 4 | Review & Hand Off | heavy | ceiling (output inherits) | Copilot | inline — human judgment |

## Workflow-wide requirements

These rules apply across stages. Whatever runs this flow carries every
entry for the whole run, from where it is set to where it is checked. A
skipped entry is a defect, even when the stage file that applies it was not
retrieved.

- **WR-01 Approved source only.** The page is built from one named artifact
  that a person has approved, with the approval on record. A draft stops
  the run. Set: Stage 1. Checked: Stage 4. Source:
  `01-frame/CONTEXT.md` step 2.
- **WR-02 Nothing added, nothing dropped.** Every sentence on the page comes
  from the source, the page brief or the template's fixed wording. Source
  content with no place in the template is reported, never left out
  quietly. Set: Stage 1. Applied: Stage 3. Checked: Stage 4. Source:
  `html-page-renderer` Steps 3 and 4.
- **WR-03 The layout is the operator's.** Templates are filled, never
  designed, repaired or edited. A page type with no template is named as a
  gap. Set: Stage 2. Checked: Stage 4. Source:
  `methodology/design-system-binding-template.md` §6.
- **WR-04 A fallback says so on the page.** A page built on a default or
  generic template carries a visible note. Set: Stage 2. Applied: Stage 3.
  Checked: Stage 4. Source: `reference/page-types.md`, "Fallback".
- **WR-05 Self-contained.** One file with inline CSS. No script, form,
  outside font, stylesheet or image, and no network call when it opens.
  Set: Stage 2 (template check). Applied: Stage 3. Checked: Stage 4.
  Source: `methodology/design-system-binding-template.md` §6.
- **WR-06 The destination fits the source.** The place the page will live,
  and who can open it there, must be allowed for the source's
  classification. If not, the run halts. Set: Stage 1. Checked: Stage 4.
  Source: `01-frame/CONTEXT.md` step 4.
- **WR-07 The flow never publishes.** The user places the file. No stage
  uploads, shares or links it. Set: Stage 1. Checked: Stage 4. Source:
  `04-review-and-hand-off/CONTEXT.md` step 5.

## Runtime block

One place that says what a run of this flow needs, for any engine or
shared skill that reads it.

- **Workflow requires:** WR-01 to WR-07 above.
- **Profile requires:** none.
- **Profile uses:** `output-prefs`. Read if present, never asked for.
- **Harvest profile:** not used. The source is one named artifact.

## Source-repo

- **Source-repo:** the operator's internal GitLab instance repo,
  `flowspaces/html-page-builder/`, set at instantiation. It is the sole
  source of truth for the instance.
- **External systems read:** the document library holding the source
  artifact and the template folder (Stages 1 to 3), read-only.
- **External systems written:** none. The agent creates the page file in
  the run's own work folder; the user moves it to where it will live.

## Run procedure

A run starts when someone asks for a page, a linkable one-pager or an HTML
version of something a flow has already produced. Stage 1 confirms the
source is approved, picks the page type, and settles who will read the page
and where it will live. Stage 2 finds the matching template, checks it is
safe, and falls back to the generic template when there is none. Stage 3
fills the template and writes one file. Stage 4 traces the page against the
source, the user opens it and approves it, and the user places it. After
hand-off the page is the user's own copy: text edits made in the document
library are not traced back, and a changed source means a new run. A person
checks each boundary; that is the method, not an inconvenience.

## Known gaps

> Per `methodology/governance-and-audit.md` §5a: each entry is a pointer.

- **`html-page-renderer` is not promoted.** Built 2026-12-30 from
  `sp-html-page-renderer` and staged `to-review`; the live Copilot test is
  open. See
  `skill-foundry/decision-log/2026-12-30-html-page-renderer-skill-build.md`.
- **No tailored templates ship here.** The operator designs them; until one
  exists for a page type, runs use the generic template with its note. See
  `decision-log/2026-12-30-scaffold-triage.md`.
- **Images are not carried in v1.** A source image or Mermaid chart becomes
  its table or a named pointer to the source. See
  `decision-log/2026-12-30-scaffold-triage.md`.

## Reference material (Layer-3)

| Artifact | Location | Covers |
|---|---|---|
| Flow Primer Brief | `flow-foundry/backlog-flow-starters/fp-html-page-builder.md` | The intent this flowspace was built from |
| Page Types | `reference/page-types.md` | The page-type manifest, placeholders per type, matching and fallback |
| Generic Page Template | `reference/generic-page-template.html` | The neutral fallback, and a starting point for the operator's own |
| Design-System Binding Template | `methodology/design-system-binding-template.md` | Binding keys, template folder rule, block placeholders (§6) |
| HTML Page Renderer | `skill-foundry/review-skills/html-page-renderer/SKILL.md` | Stage 3's fill, write and trace method |
| Provenance spec | `methodology/provenance-spec.md` | Frontmatter and data-handling roles |
| Governance & Audit | `methodology/governance-and-audit.md` | Gate requirements |
