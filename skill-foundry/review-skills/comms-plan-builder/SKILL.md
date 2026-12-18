---
name: comms-plan-builder
description: >
  Lays a communications campaign's touchpoints against its key date,
  builds the validation tracker from the segments that must confirm
  something, and draws the timeline as a Mermaid gantt (rendered image
  where the engine can, raw source always, table fallback) whose colors
  come from the design-system binding and always sit beside a status word.
  Invoke at comms-builder Stage 4 (campaign lane), or standalone on "build
  a comms timeline for this change". Do NOT use for project schedules,
  delivery roadmaps, a one-off message, or exec status decks.
# --- provenance (house layer) ---
id: comms-plan-builder
type: skill
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-18
updated: 2026-12-18
owner: operator
source: human+ai
generated-by: skill-foundry
generated-by-version: "1.6"
data-class: public
related:
  - "[[sp-comms-plan-builder]]"
  - "[[comms-builder]]"
  - "[[comms-types-and-lanes]]"
  - "[[timeline-and-validation-tracker]]"
  - "[[design-system-binding-template]]"
---

# Comms Plan Builder

Turns a confirmed audience map and a key date into a campaign plan: who
hears what, when, through which channel, and who must confirm what by
when. It plans; it never drafts the messages (that is `comms-drafter`) and
never sends them. Its caller is `comms-builder` Stage 4.

## Flow Diagram

```mermaid
flowchart LR
    Start(["Trigger: audience map<br/>+ key date + binding"]):::start --> T["Step 1 — Lay default touchpoints<br/>against the key date"]:::process
    T --> R["Step 2 — Fill each touchpoint;<br/>assign draft ids"]:::process
    R --> V["Step 3 — Build the<br/>validation tracker"]:::process
    V --> G["Step 4 — Write the gantt<br/>with binding color roles"]:::process
    G --> M{"Engine can<br/>render Mermaid?"}:::decision
    M -->|Yes| I["Step 5a — Render image<br/>+ keep raw + table"]:::process
    M -->|No| F["Step 5b — Raw + table,<br/>with a render-status note"]:::halt
    I --> Output(["Output: comms plan<br/>+ timeline + tracker"]):::output
    F --> Output

    classDef start fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef process fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef output fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef halt fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Triggering intent

- **Fires on:** `comms-builder` Stage 4, campaign lane; standalone on
  "build a comms timeline for this change", "lay out the touchpoints for
  this rollout", "make a validation tracker for the app teams".
- **Does not fire on (near-misses):** a project schedule or delivery
  roadmap (that is planning work, not comms); a single message (one-off
  lane skips Stage 4); an executive status deck (`executive-slide-digest`);
  writing the messages themselves (`comms-drafter`).

## Method

### Step 1 — Lay the touchpoints

1. Read the comms type and key date (T) from `work/01-framing-brief.md`
   and the window start from `work/02-context-sheet.md`. If they differ,
   stop and raise it: the key date must equal the record's window start,
   unless the user confirms otherwise and the reason is recorded.
2. Apply the default touchpoint set for the type from the flow's
   `reference/comms-types-and-lanes.md` (for change implementation: T-14
   announce, T-7 validation request, T-2 reminder and bridge invite, T
   start notice, T all-clear, delay notice in reserve, T+1 validation
   summary).
3. Turn offsets into calendar dates. A date that lands on a weekend or a
   holiday the user names moves to the previous working day; say so.
4. Show the list and let the user add, drop or move touchpoints.

### Step 2 — Fill each touchpoint

For each touchpoint: date, segments (from `work/03-audience-map.md`),
channel (the segment's channel unless the user overrides), sender (a role
or group), touchpoint kind (the ids in the flow's
`reference/default-message-templates.md`, so `comms-drafter` can pick a
template), and a **draft id** (`D1`, `D2`, …). One touchpoint going to
several segments with different content gets one draft id per segment.
A reserve touchpoint (delay or rollback notice) is marked "reserve" and
still gets its draft id.

### Step 3 — Build the validation tracker

One row per validation ask in the audience map: what is validated, team
(group), what is confirmed, due date, status (`not started`), evidence
link (empty). A segment marked "validates" with no row is a defect.

### Step 4 — Write the gantt

1. Write a Mermaid `gantt` per `reference/timeline-and-validation-tracker.md`:
   one section per phase, the key window tagged `crit`, open validation
   windows `active`, sent touchpoints `done`, milestones as `milestone`.
2. Read the color roles from the design-system binding
   (`timeline-colors`); with no binding, use the neutral default. Put them
   in the `%%{init}%%` block. Check every text-on-fill pair at 4.5:1; a
   failing pair falls back to the neutral default for that role and is
   reported by name.
3. Every task label carries its status word (SENT, OPEN, UPCOMING, KEY
   WINDOW, MILESTONE). Color is never the only signal.
4. Add the legend line under the chart.

### Step 5 — Render, and always keep the source

- **5a.** Where the engine can render Mermaid to an image, render it to
  `work/04-timeline.png` with the engine's own capability. Never send plan
  content to an outside renderer.
- **5b.** Where it cannot, say so in one line and continue.
- Either way, keep the raw Mermaid in a fenced block and add the table
  fallback (date, touchpoint, segments, channel, status). Jira targets get
  the table and a link, never Mermaid.

**Worked example.** Change implementation, window Sat 17 Jan. T-14 lands
on Sat 3 Jan, so the announce moves to Fri 2 Jan. Three segments; app
owners validate. Seven touchpoints, nine draft ids (the announce splits by
segment). The tracker has one row per validating application group. The
operator's binding swaps `key-window` to a darker fill; the gantt's `crit`
color changes and nothing in the plan table changes. The agent cannot
render images in this session: render status says "raw only — engine has
no Mermaid render", and the table ships.

## Inputs and grounding

Reads: `work/01-framing-brief.md`, `work/02-context-sheet.md`,
`work/03-audience-map.md`; the flow's `reference/comms-types-and-lanes.md`
and `reference/timeline-and-validation-tracker.md`; the operator's
design-system binding for `timeline-colors` (neutral default without one).
If the operator's template folder holds a `comms-plan` page template, the
plan page follows it under the rule in
`methodology/design-system-binding-template.md` §6.

Writes: `work/04-comms-plan.md` (touchpoint table with kinds and draft ids,
validation tracker, legend, raw Mermaid, table fallback, render-status
line) and `work/04-timeline.png` when rendered.

## Data boundary

- Handling role: `ceiling`.
- Sanctioned engines: Copilot. Rovo does not run this skill; it may later
  publish the plan page from a commit packet at Stage 8.

## What this skill is not

- **Not a drafter.** It assigns draft ids; `comms-drafter` writes them.
- **Not a project planner.** It schedules messages, not work.
- **Not a renderer of last resort.** No outside rendering service, ever.
- **Not a brand designer.** Colors come from the binding or the neutral
  default only.

## Review criteria

One output is acceptable when:

1. The gantt parses as Mermaid.
2. The key window on the gantt matches the window start in the context
   sheet (or a recorded, user-confirmed exception).
3. Every touchpoint row has a kind and a draft id, reserve ones included.
4. The tracker lists every segment marked "validates" in the audience map.
5. Every colored task carries its status word, and swapping the binding's
   color roles changes the gantt colors without editing the plan.

## Changelog

- **1.0** (2026-12-18) — Initial build from `sp-comms-plan-builder` (clean
  path). Adds touchpoint kinds to each row so the drafter can match
  templates. Log:
  `skill-foundry/decision-log/2026-12-18-comms-builder-skills-build.md`.
