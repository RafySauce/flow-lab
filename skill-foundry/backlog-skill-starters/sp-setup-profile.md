---
id: sp-setup-profile
title: "Skill Primer Brief — Setup Profile (Copilot memory)"
type: skill-primer-brief
artifact-version: "0.5"
status: living
truth-level: to-review
created: 2026-12-12
updated: 2026-12-13
owner: operator
source: human+ai
data-class: public
related:
  - "[[db-copilot-engine-runtime-design]] (thread T2)"
  - "[[ai-refinement]]"
  - "[[sp-context-harvest]] (thread T4, harvest profile reads setup fields)"
---

# Skill Primer Brief — Setup Profile

> Intake path 1. Filed 2026-12-12 from thread T2 of the Copilot runtime
> decision brief. All example values are fictional.
>
> **Built 2026-12-12** as `../review-skills/setup-profile/SKILL.md` v1.0. One change from
> this brief: `provenance-label` was dropped from the registry, because the `ai-refinement`
> runtime block derives the label from WR-01 and declares it "Not from the profile."

## Purpose

Give every flow the user's stable working context (team, Jira areas, cadence,
preferences) from Copilot memory, so no flow asks for it again, while keeping
what a flow *requires* the same for every user. It replaces the "who are
you, which project, which board" questions that each flow's Stage 01 asks
today.

## Triggering intent

Triggers:
- The orchestrator starts any flow run (read mode: silent apart from a
  three-line header).
- "Set up my profile", "first time using this agent", or a required field is
  missing (setup mode).
- "Show my profile", "what do you know about me", "my team changed", "forget
  my profile" (review mode).

Near-misses (do not trigger):
- Gathering context about the *work* (tickets, pages, meetings). That is
  context-harvest (T4).
- Remembering facts about other people, or the content of a ticket. Refuse,
  and say why.
- Changing what a flow requires. That is the HUB's job.

## Method sketch

### 1. Field registry (one, global)

There is one registry for all flows. It lives inside the skill text, so it
works even when retrieval misses, and it is mirrored here as method. HUBs
reference keys and never define fields. Cap: twelve keys.

- `role`: job role, generic. Example: delivery lead, infrastructure.
- `team-code`: team or org code. Example: INFRA-PLAT.
- `jira-projects`: project keys only. Example: PLAT, NETOPS.
- `confluence-spaces`: space keys only. Example: PLATDOC.
- `cadence`: sprint and PI rhythm. Example: 2-week sprints, quarterly PI.
- `default-maturity`: starting maturity path (T3). Example: Scaffold.
- `default-depth`: context depth (T4). Example: Smart Context.
- `checkpoint-style`: how reviews are shown. Example: facts, assumptions,
  unknowns as lists.
- `output-prefs`: format and length. Example: short; Word for leadership.
- `provenance-label`: the label every commit must carry. Example: ai-assisted.

**Never allowed in memory,** whatever the request: names of people, ticket or
page content, customer data, financials, security architecture (hosts, IPs,
controls), unreleased org changes, or credentials. The reason is that memory
has no Purview audit or retention.

### 2. Encoding (memory is free text)

Copilot memory stores sentences, not fields. Each field is therefore one
sentence with a fixed prefix and a month stamp:

`flow-profile · team-code: INFRA-PLAT (set 2026-12)`

- The prefix gives Work IQ one term to search, and lets the user find every
  line in Settings > Personalization.
- One fact per line, so each line can be corrected or deleted on its own.
- The month stamp shows freshness without asking.
- A list value uses commas. If a HUB needs a single value, for example one
  project, the skill asks which one once per run.

### 3. Read pattern (start of every run)

1. Run one Work IQ query for `flow-profile`. Don't query again at each stage;
   the values go into the run's context snapshot (T4) and are carried from
   there.
2. Parse the lines into keys. Unknown `flow-profile` lines are ignored here
   and flagged in review mode.
3. Compare the keys with the HUB's `profile-requires` list.
4. Show a three-line header, then continue:
   - Using: team INFRA-PLAT, projects PLAT and NETOPS, Scaffold, Smart Context.
   - Missing (this flow requires it): `cadence`. Ask once, inline.
   - Stale (over 6 months): `jira-projects`. Still used, and flagged at the
     checkpoint.
5. For a missing required field, first look in the connectors (for example,
   the Jira projects the user works in most, or their Confluence spaces).
   A value found there is shown as a *suggested* value with its source, and
   the user confirms it in the same reply as the header. Only when no
   connector has it does the skill ask, once, inline. Either way the value is
   used for this run and offered as a save at the end. The run never blocks
   on setup.

### 4. Save pattern (confirmed by the user, because agents can't write memory)

1. Ask only about missing or changed keys, one question each, using the
   registry example as a hint.
2. Run the forbidden-content check on each answer.
3. Prebuild one ready-to-send prompt per key, so the user selects each one
   and presses Enter. Each prompt is one clear statement, which keeps one
   memory per fact (operator decision):
   `Remember: flow-profile · cadence: 2-week sprints, quarterly PI (set 2026-12)`
   `Remember: flow-profile · team-code: INFRA-PLAT (set 2026-12)`
   Fall back to copy and paste where the surface can't offer a selectable prompt.
4. Memory is available right away (confirmed by the operator), so the skill
   re-reads `flow-profile` in the same session and confirms that each line
   landed. If one didn't, say so plainly and offer that line again.

### 5. Review, correct, clear

- **Review:** list every `flow-profile` line with its key, value, and age.
  Flag unknown keys, duplicates, and anything that looks like forbidden content.
- **Correct:** give the new `Remember:` line *and* the old line to delete in
  Settings. If a key has two lines, the newer stamp wins and review flags the pair.
- **Clear:** the agent can't delete memory. Give the steps in Settings, list
  the lines to remove, and confirm on the next read that they're gone.
- **Nudge:** when any key passes 6 months, suggest a review at the end of a
  run. Do this once, not on every run.

### 6. Who picks the fields: declared floor, open ceiling

Decided by the operator on 2026-12-12.

- **Floor.** Each HUB lists the registry keys it requires, in its runtime
  block (see 7). Required values come only from those keys and go on the record.
- **Ceiling.** The orchestrator may use any other memory that bears on the
  run, such as a tone preference or a recurring stakeholder *role*. It is used
  only as a labeled **assumption**, and it is shown at the checkpoint under
  "From your memory (assumed)".
- An assumption from memory never fills a required field. It reaches the
  commit packet only if the user confirms it at the checkpoint. It then
  carries the source `user-confirmed`, for this run only.
- No names of people are written to output from the ceiling, even if memory
  holds them. Use a role instead.

### 7. HUB declaration (shared runtime block)

One block per HUB, shared with T1 (workflow-wide requirements) and T4
(harvest profile), so a HUB has one place that says what it needs at runtime:

```
## Runtime block
workflow-requires: provenance label on every committed item; ...
profile-requires: team-code, jira-projects, provenance-label
profile-uses: cadence, default-maturity, default-depth
harvest-profile: anchor, targets, default depth, surfaces
```

- The exact syntax follows T1's `WR-nn` requirement-block form (agreed by
  T1 and T5). The key names above show the content, not the final syntax.
- `profile-requires` is checked and asked for when missing.
- `profile-uses` is read if present and never asked for.
- Neither list may name a key that is outside the registry.

### 8. Handoff to the orchestrator

The skill returns one short profile block, which the orchestrator carries in
the snapshot:

- `found`: key, value, and set month.
- `missing`: required keys still unanswered.
- `stale`: keys over 6 months.
- `assumed`: ceiling items (a sentence each), for the checkpoint.

Every required value is cited with the source `user-profile (set YYYY-MM)`,
which is separate from harvested evidence. Rovo can't read this memory, so
it receives the values already confirmed, through the commit packet, with
the same source tag.

### 9. Registry upkeep

- A new key needs a PR to this brief (later the skill's spec) and to the skill text.
- To qualify, a key must sit within Copilot memory's ceiling, change less often than once a
  quarter, and be required by at least one HUB or used by at least two.
- When a key is retired, review mode flags its lines for deletion.

### 10. Degrade paths

- **Memory turned off by an admin, or Work IQ unavailable:** say so in one
  line, ask the required keys inline, and offer no saves. The flow runs as it
  does today.
- **Implicit memories** (Copilot saving things from chats by itself): the
  ceiling can see them too, so the no-names rule and the assumption label
  still apply.

## Inputs and data boundary

- Inputs: the Work IQ memory read and the HUB runtime block.
- Handling role: `ceiling` for Copilot memory (team codes, project keys, preferences).
- Engine: the Copilot agent only (Work IQ). Rovo gets the values through the commit packet.
- Size: Copilot skills take up to 20,000 characters of instructions plus
  bundled files that load on demand (per T5's check of Microsoft docs). The
  registry stays in the instruction text, not a bundled file, so it is always
  loaded. Target: under 8,000 characters.

## Demand source

The `ai-refinement` usage review (Oct to Dec 2026), ask #3: a cross-workflow
setup skill using Copilot memory. Decision 2 of the runtime decision brief.

## Non-goals

- No OneDrive or SharePoint profile file (operator decision).
- No per-flow profiles. One profile serves all flows.
- The agent never writes, deletes, or edits memory.
- No data about people, ever.
- Does not change what any flow requires.

## Definition of done

- A new user goes from no profile to a working run with at most one inline
  question per required field, and leaves with copy-ready `Remember:` lines.
- A returning user's run starts with the three-line header and no setup questions.
- Review mode lists, flags, and gives exact steps to correct or clear.
- The forbidden-content check refuses a person's name and a ticket summary.
- A ceiling assumption shows up at the checkpoint, and it stays out of the
  commit packet unless the user confirms it.
- One end-to-end `ai-refinement` run in which `provenance-label` came from
  the profile and survived to the commit packet, with a return slip.

## Tests before build (in the operator's tenant)

- Answered 2026-12-12: new memories show up right away, so the skill can
  confirm a save in the same session.
- Mitigated 2026-12-12: if a read misses a line, the connector look-up in
  read step 5 fills the gap with a suggested value. It is still worth one quick
  test with 10 lines, to see whether Work IQ returns them all.
- Answered 2026-12-12: one `Remember:` statement per key, never a multi-line batch.
- Answered 2026-12-12: Copilot also saves implicit memories from chats, but
  the explicit `Remember:` statement is what reliably saves a line. Implicit
  memories reach the ceiling, so the no-names rule and the assumption label
  apply to them, and review mode also scans for names outside the prefix.
