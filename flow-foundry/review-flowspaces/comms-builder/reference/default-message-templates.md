---
id: default-message-templates
title: "Default Message Templates"
type: template
artifact-version: "1.1"
status: living
truth-level: to-review
created: 2026-11-07
updated: 2026-12-18
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[comms-builder]]"
  - "[[comms-drafter]]"
  - "[[design-system-binding-template]]"
---

# Default Message Templates

Stage 5 uses these only when the instance's `template-path` is unset or has
no template for a touchpoint kind. They are deliberately plain, so the
requester can review and tweak them fast. Placeholders in `<angle
brackets>` are filled from cited inputs; anything the inputs lack becomes
`[NEEDS INPUT: …]`.

An operator template replaces a default when its file name starts with the
default's **kind id** (the `id:` under each heading below), per the
template folder rule in `methodology/design-system-binding-template.md`
§6. For example `reminder.email.html` replaces the reminder for email,
and `reminder.html` replaces it for every channel.

## Placeholders

Operator templates write placeholders as `{{name}}`. The defaults below
use the same names in `<angle brackets>` prose. `comms-drafter` fills them
only from cited inputs.

| Placeholder | Filled from |
|---|---|
| `{{subject}}` | The drafted subject line |
| `{{what}}` | Short description of the change or event (context sheet) |
| `{{date}}` / `{{window}}` | Key date or planned window with timezone (context sheet) |
| `{{services}}` | Affected services (context sheet) |
| `{{impact}}` | What this means for the segment (audience map) |
| `{{action}}` / `{{due}}` | What the segment must do, and by when (audience map) |
| `{{how}}` | How to do it, or where the steps are (audience map or brief) |
| `{{confirm}}` | How to confirm it is done (tracker or brief) |
| `{{segment}}` | Segment name (audience map) |
| `{{sender}}` | Sending role or group (comms plan) |
| `{{record}}` | Record number and link (context sheet) |
| `{{next-update}}` | Time of the next update (comms plan) |
| `{{validation-summary}}` | Tracker summary (comms plan) |
| `{{questions}}` | Question owner group or channel (audience map) |

One more kind has no default here: `comms-plan` (channel `page`), the
Stage 4 plan page. Without an operator template it uses the layout in
`timeline-and-validation-tracker.md`.

Every template follows four rules: the subject leads with the action or the
date; the first line says what is happening and whether the reader must act;
one ask per message; a named place for questions.

## Announce (awareness or change)

`id: announce`

```text
Subject: <What> on <date> — <no action needed | action needed by <date>>

<One sentence: what is changing and when.>

What this means for you: <segment-specific impact>.
What you need to do: <action and date, or "Nothing.">
Reference: <record number / page link>
Questions: <group or channel>
```

## Action request / validation request

`id: action-request` · `id: validation-request` (same default)

```text
Subject: Action needed by <date>: <the action>

<One sentence: why we are asking.>

Please <action> by <date>. <How to do it, or where the steps are.>
When done: <how to confirm — reply, form, tracker row>.
If you can't make the date: <who to tell>.
Questions: <group or channel>
```

## Reminder

`id: reminder`

```text
Subject: Reminder — <action or event> on <date>

<One sentence restating what is happening and when.>
<If action: "If you have already <done it>, thank you — no need to reply.">
Questions: <group or channel>
```

## Day-of start notice

`id: day-of`

```text
Subject: Starting now: <change> (<window>)

<Change> has started and is planned to finish by <time, timezone>.
During the window: <what people will notice>.
Next update: <time or "at completion">.
Report problems to: <channel>
```

## All-clear

`id: all-clear`

```text
Subject: Complete: <change>

<Change> finished at <time>. <Services> are available.
<If validation: "Validation status: <summary from tracker>.">
If something looks wrong: <channel>
```

## Delay or rollback notice

`id: delay-notice` · `id: rollback-notice` (same default)

```text
Subject: <Delayed | Rolled back>: <change>

<Change> has been <delayed to <new date> | rolled back>. <Services> are
<available as before | status>.
What this means for you: <impact>.
Next update: <when>.
Questions: <group or channel>
```

## Response plan — initial, update, resolved

`id: response-initial` · `id: response-update` · `id: response-resolved` (same default)

```text
Subject: <Initial notice | Update <n> | Resolved>: <short name>, <record number>

What's happening: <impact in plain terms — no technical detail>.
Who is affected: <segments or services>.
What you need to do now: <action, or "Nothing at this time.">
Next update: <time | "none — this is resolved">.
Questions: <group or channel>
```

## Follow-up

`id: follow-up`

```text
Subject: Follow-up: <what> — <remaining action, or "no action needed">

<One sentence: what happened and where it stands now.>
Still to do: <action and date, or "Nothing.">
Reference: <record number / page link>
Questions: <group or channel>
```

Response-plan drafts never carry exploit details, configurations, IP
addresses, or control descriptions (`comms-types-and-lanes.md`).
