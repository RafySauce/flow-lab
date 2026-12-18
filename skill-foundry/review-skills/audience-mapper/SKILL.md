---
name: audience-mapper
description: >
  Turns "tell the people affected by X" into named audience segments, each
  with what changes for them, what they must do and by when, what they can
  ignore, whether they validate, their channel and who answers their
  questions, so no group is missed and nobody gets a message that is not
  theirs. Segments are roles, groups or distribution lists, never people.
  Invoke at comms-builder Stage 3, or standalone on "who needs to hear
  about this and what does each group need to know". Do NOT use for
  requirements stakeholder mapping (ai-refinement), a Kanban socialization
  plan (statik-adoption), or anything that needs named individuals.
# --- provenance (house layer) ---
id: audience-mapper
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
  - "[[sp-audience-mapper]]"
  - "[[comms-builder]]"
  - "[[audience-segment-view]]"
  - "[[platform-stakeholder-register]]"
---

# Audience Mapper

Decides with the requester who hears about a subject and what each group
needs from it. It proposes; the requester confirms. Its caller is
`comms-builder` Stage 3; it also runs on its own for a quick "who needs to
know" answer.

## Flow Diagram

```mermaid
flowchart LR
    Start(["Trigger: framing brief<br/>+ context sheet"]):::start --> S["Step 1 — Start from default<br/>segments; keep, drop, split, add"]:::process
    S --> G["Step 2 — Ground against<br/>a register, or ask"]:::process
    G --> V["Step 3 — Fill one view<br/>per segment"]:::process
    V --> X["Step 4 — Mark validators;<br/>resolve conflicts with the user"]:::process
    X --> Output(["Output: confirmed<br/>segment table"]):::output

    classDef start fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef process fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef output fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef halt fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Triggering intent

- **Fires on:** `comms-builder` Stage 3; standalone on "who needs to hear
  about this", "which groups does this change touch and what does each
  need to do", "split the audience for this announcement".
- **Does not fire on (near-misses):** stakeholder mapping for
  requirements (`ai-refinement` Stages 02–03); a Kanban rollout and
  socialization plan (`statik-adoption` Stage 08); a contact list of named
  people; deciding whether to communicate at all (`comms-builder` Stage 1).

## Method

### Step 1 — Propose segments

1. Start from the three default segments in the flow's
   `reference/audience-segment-view.md`: application owners, technical
   owners, business users.
2. Test each against the affected services and actions in
   `work/02-context-sheet.md` (or the user's description, if Stage 2 was
   skipped). **Keep** a segment the subject touches; **drop** one it does
   not, with a one-line reason; **split** one whose members need different
   actions (for example application owners who validate versus those who
   only need to know); **add** one the defaults miss (for example a
   service desk that will field calls).
3. Name each segment by role, group or distribution list. A segment named
   for a person is renamed to the person's role or group, and the user is
   told why.
4. One-off lane: stop at one or two segments.

### Step 2 — Ground

Where the instance has a stakeholder register for the domain, match each
segment to its register entry and record "grounded". Where it has none, or
a segment has no entry, ask the user who the segment is reached through
and record "ungrounded". Never guess a distribution list.

### Step 3 — Fill one view per segment

Fill the view shape in `reference/audience-segment-view.md`: what changes
for them (in their terms, one or two sentences), what they must do and by
when (or "nothing"), what they can ignore, whether they validate, the
channel, and who answers their questions. Every date and action comes from
the context sheet or the framing brief; a missing one is
`[NEEDS INPUT: …]`.

### Step 4 — Validators and conflicts

1. Mark each segment that must confirm something (an application team
   checking its service after a change, for example) with what it
   validates and by when. Every validation ask needs an owner group; one
   without an owner is raised to the user, not dropped.
2. Take each conflict carried from Stage 2 to the user. Record the
   resolution and who chose it, or "escalated" with where it went.
3. Present the segment table for confirmation. Record the requester's
   confirmation in the output.

**Worked example.** A shared file-transfer platform moves to new servers
over a weekend. Defaults: application owners kept and split into
"application owners whose jobs use the platform" (validate their transfers
Monday by 10:00) and "other application owners" (dropped: not touched).
Technical owners kept (update a firewall request; see the change record).
Business users kept (no action; transfers pause during the window). Added:
the service desk (expect calls Monday morning; script link). No register
exists, so all four are "ungrounded" and the user names each group. The
context sheet listed a date conflict; the user confirms the change record's
date.

## Inputs and grounding

Reads: `work/01-framing-brief.md` (audience in plain words, comms type,
lane, whether actions or validation exist); `work/02-context-sheet.md` when
Stage 2 ran (services, impact, actions, conflicts); the flow's
`reference/audience-segment-view.md`; the instance's stakeholder register,
if one exists. Never reads an HR or directory system to find people.

Writes: `work/03-audience-map.md`, with the segment table (segment,
identified by, what changes, action and due date, validates? and what,
channel, question owner), a grounded or ungrounded mark per segment, each
dropped default with its reason, the conflict resolutions, and the
requester's confirmation.

## Data boundary

- Handling role: `ceiling`.
- Sanctioned engines: Copilot. Rovo does not run this skill.
- No personal names in the output, ever. Groups and distribution lists only.

## What this skill is not

- **Not a contact finder.** It names groups the user or the register
  supplies; it never looks people up.
- **Not a drafter.** What each segment is told, word for word, is
  `comms-drafter`'s job.
- **Not a scheduler.** When each segment hears is `comms-plan-builder`'s job.
- **Not a requirements stakeholder map.** That is `ai-refinement`.

## Review criteria

One output is acceptable when:

1. For a sample platform change, there are three to five segments, each
   with a concrete action and date, or "nothing".
2. Every segment that must validate is marked, with what and by when, and
   has an owner group.
3. The output holds no personal names.
4. With no register, the skill asks and marks "ungrounded" rather than
   guessing a group or list.
5. Every dropped default segment carries a reason, and no all-hands
   segment hides who must act.

## Changelog

- **1.0** (2026-12-18) — Initial build from `sp-audience-mapper` (clean
  path). Log:
  `skill-foundry/decision-log/2026-12-18-comms-builder-skills-build.md`.
