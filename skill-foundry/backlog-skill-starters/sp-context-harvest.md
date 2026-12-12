---
id: sp-context-harvest
title: "Skill Primer Brief — Context Harvest"
type: skill-primer-brief
artifact-version: "0.2"
status: living
truth-level: to-review
created: 2026-12-12
updated: 2026-12-12
owner: operator
source: human+ai
generated-by: ecosystemic-thinking-partner
data-class: public
related:
  - "[[db-copilot-engine-runtime-design]]"
  - "[[ai-refinement]]"
  - "[[documentarian]]"
  - "[[doc-evidence-gatherer]]"
  - "[[session-continuation-handoff]]"
---

# Skill Primer Brief — Context Harvest

> Hand-raised from open thread T4 of `db-copilot-engine-runtime-design`
> (`flow-foundry/backlog-flow-starters/`, PR #66). Nothing is built.
> Written without tables on purpose: it is meant to survive SharePoint
> retrieval as-is.

## Purpose

Gather a flow's grounding context **once**, at the start of a run, and hand
every later stage a single **context snapshot** to work from. Replaces the
observed stop-and-go pattern where each stage reopens enterprise search and
re-orients to facts it already found.

The skill owns the *mechanics* (scope proposal, one confirmation, the sweep,
the screen, the snapshot, freshness). Each flow owns the *judgment* of what
to look for, through a short **harvest profile** its HUB declares.

## What already exists (use before build)

Most of the method is already in the repo, spread across flows. This skill
is mainly an extraction, not an invention.

- `ai-refinement` Stage 01 step 8, `supporting_context_research`: context
  prompt, work-focus profiles, confirm-then-hunt, top-3 recency, 6-month
  window, one-level child sweep, `research_confidence` tags, the research
  record with not-found gaps. This becomes the skill's core.
- `doc-evidence-gatherer`: scope confirmation before any read, Microsoft
  365 sources with the strictest screen for mail and chat, outcome vs. plan
  statements, open evidence questions, per-entry source surface.
- `session-continuation-handoff`: the state-not-instructions shape the
  snapshot export reuses.
- `cab-change-manifest`, `m365-accomplishments-gatherer`,
  `sp-comms-context-linker`: read-access probes and record-anchored
  gathering. These keep their own boundaries (see Non-goals).

## Triggering intent

- **Fires on:** a flow's harvest step (first in `ai-refinement`, replacing
  Stage 01 step 8); standalone on "pull the context for this," "go deep on
  this before we start," "refresh the snapshot," "how fresh is what you
  found?"
- **Does not fire on:** eliciting answers from the user
  (`context-elicitation`); an engineer's own review-period evidence
  (accomplishments gatherers); a CAB-window change sweep
  (`cab-change-manifest`); pulling named records into a comms sheet
  (`comms-context-linker`); reading or saving the user's setup profile
  (T2's skill); anything that writes.

## Method sketch

1. **Load inputs.** The flow's harvest profile, the user's request and any
   material they attached, the **host context** (below), and the setup-profile fields the HUB declares
   (from T2: recurring Jira areas, documentation spaces, team code,
   planning cadence). Setup fields seed the scope; they are not evidence.
   **Host context comes first.** What the user has open when they start the
   agent is usually what the work is about. Opened in Outlook, start from
   the mail thread they are viewing. Opened in a Teams chat or meeting
   chat, start from that meeting's recap or summary. The host item is
   screened like any other source, named back to the user in the scope
   proposal ("starting from the open thread about X"), and the user can
   drop it in the same reply. `[NEEDS INPUT: verify on the tenant that the
   agent can read the open Outlook item and the current Teams chat's
   recap; if not, the degrade path is to ask the user to paste or link
   it.]`
2. **Pick the depth.** Propose Smart Context or Deep Discovery (below)
   from the profile's default, the work-item type, and the request. One
   line, changeable in one word.
3. **Propose the scope once.** Surfaces, spaces and projects, search
   terms, document types, time window, and any named people or teams
   (as roles in anything written). The user confirms, trims, or redirects
   in one reply. This is the run's only scope confirmation unless the
   scope is reopened.
4. **Probe access.** One test read per surface (live, excerpt-only,
   unavailable), as `content_access_verification` already does. Unavailable
   surfaces become gaps, not silent skips.
5. **Sweep and screen.** Run the confirmed searches in one pass. Apply the
   data-safety screen to every item before it enters the session; mail and
   chat get the strictest screen (work facts only, cite by reference, no
   unapproved attribution). Exclude the flow library itself from search
   results (see Risks).
6. **Present candidates, user selects.** Title, location, why it looks
   relevant, freshness. Selection and the scope confirmation can be the
   same reply when the candidate list is short.
7. **Write the snapshot** (shape below) and hand it to the flow.
8. **Hold the line.** Later stages read the snapshot. A stage that needs
   something the snapshot lacks records a **snapshot gap**; it does not
   search. Gaps are resolved at the run's checkpoint, or by a reopen.

## Depth: Smart Context and Deep Discovery

**Smart Context (default for most runs).**
- Sources: the host context, the setup profile, attached material, items
  linked from them (one hop), and the top-3 recent Jira projects, Confluence spaces, and
  SharePoint/OneDrive locations (today's defaults).
- Window: 6 months.
- Surfaces: Jira, Confluence, SharePoint/OneDrive. Mail, Teams, and
  meetings only when the user names a specific thread or meeting.
- Child sweep: one level.
- Size cap: about 10 selected items `[NEEDS INPUT: confirm the number]`.

**Deep Discovery (opt-in, or proposed).**
- Adds Teams, mail, meeting recaps and transcripts, and prior completed
  work of the same type in the same area.
- Window: 12 months `[NEEDS INPUT]`; named-party expansion; child sweep two
  levels.
- Size cap: about 25 items, summarized in the snapshot rather than carried
  whole.
- **Proposed** (never automatic) when: the item is a Solution or Portfolio
  Epic, the user says "go deep," or a Smart pass leaves a key expected
  document not found (for example no SAD for engineering work).

Upgrading from Smart to Deep mid-run is a reopen: it adds to the snapshot,
and it doesn't start over.

## The context snapshot

One block, produced once, carried by reference. Kept small enough to sit in
the conversation for the whole run.

- **Header:** flow and profile, depth, harvested-at time, confirmed scope
  (surfaces, window, terms), and surfaces that were unavailable.
- **Sources:** each selected item with its reference, surface, last-modified
  date from the source, `research_confidence`, and a volatility class.
- **Findings,** kept in three visible groups: **facts** (cited),
  **assumptions** (including anything drawn from memory or inference, so
  labeled), and **unknowns** (not-found documents, open evidence
  questions).
- **Related work, stakeholders (by role), dependencies:** cited candidates,
  never decisions. The flow's own stages still confirm them.
- **Field coverage:** for each required field of the target schema the
  profile names (for `ai-refinement`, the work-item type's required fields
  in `reference/work-item-schemas.md`), whether the snapshot holds
  evidence for it (cited), only an inference (labeled), or nothing yet. A
  field with nothing becomes a question the flow can carry into the item
  itself, such as an open scoping or dependency question, rather than a
  blank.
- **Snapshot log:** reopens and refreshes, one line each.

The facts, assumptions, and unknowns split, plus field coverage, is what
T3's single checkpoint shows the user, so the checkpoint costs nothing
extra to assemble. Field coverage, not word count, is the measure of a
good harvest: the run is ready when the required fields for the chosen
type and maturity have evidence or an explicit open question.

## Freshness without re-searching

The question in the usage review was how to show freshness without
re-running searches. The design answer: **search once, re-read
selectively, and display age by default.**

- **Every source carries two dates:** when the source last changed and when
  this run read it. Both come from the sweep, so no extra calls are needed.
- **Volatility class by surface,** set in the skill, not guessed per item:
  - fast: Teams chat, mail threads, in-progress Jira items;
  - medium: closed Jira items, meeting recaps, change records;
  - slow: SADs, runbooks, SOPs, architecture pages.
- **Default display is one line,** for example: "Snapshot is 3 hours old.
  Two fast-moving sources may have changed since then." No search runs to
  produce it.
- **Refresh is a targeted re-read, never a new search.** It re-reads only
  the cited items, by reference, and only the fast and medium ones unless
  asked. Changed items are flagged in the snapshot log.
- **Refresh happens** when the user asks, before the run's checkpoint if
  the snapshot holds fast sources older than a threshold
  `[NEEDS INPUT: suggest 4 hours]`, and when a run resumes in a new
  session. Stage 06 already reads Jira live at commit, so commit needs no
  extra refresh.
- **Reopen (widening the search) happens only** when the user asks, a new
  person, system, or team enters the request, the depth goes up, or the
  checkpoint names a gap the user wants filled. Each reopen is a scope
  proposal and a confirmation, logged as a delta.

## Harvest profile (declared per flow)

A short block in each HUB, six lines at most, so the shared skill stays
flow-neutral:

- **Anchor:** what the harvest centers on (a request, a closed item, a
  review period, a change window).
- **Target fields:** the schema whose required fields the harvest should
  cover, by work-item type and maturity.
- **Targets:** document types to look for (today's work-focus profiles for
  `ai-refinement`; job-type modes for `documentarian`).
- **Default depth,** and when to propose Deep.
- **Surfaces allowed,** and any the flow forbids.
- **Setup-profile fields used** (T2's declared list).

Proposed first profile, `ai-refinement`: anchor is the request; targets are
the engineering, operations, or mixed work-focus profiles; target fields
are the chosen type's required fields at the chosen maturity, with the
stakeholder register and conflict axis weighted for Feature and above;
Smart by default, Deep proposed for Solution and Portfolio Epics; all read surfaces;
fields are recurring Jira areas, documentation spaces, team code, and
planning cadence.

## Inputs and data boundary

- Max data-class: internal. Confidential content halts the sweep, as in
  `doc-evidence-gatherer`.
- Read-only on every surface. A run that wrote anything has failed.
- Engines: Copilot first (Work IQ memory read, Microsoft 365 reach, Jira and
  Confluence through read connectors). The method stays engine-neutral, so
  Rovo can run the Atlassian-only subset and a chat session can run the
  paste-only degrade path.
- The snapshot lives in the conversation. It is never written to memory
  (memory holds who the user is, has no audit trail, and agents can't write
  it). For a new session it is exported in the
  `session-continuation-handoff` shape for the user to carry.

## Demand source

Usage review of `ai-refinement` on Copilot, Oct to Dec 2026, ranked asks 4
(one-pass harvest with a snapshot) and 5 (Smart and Deep depth). Discovery
was the strongest part of the run; reopening it stage by stage was the
slowest. Decision brief open thread T4.

## Rollout

1. `ai-refinement` only. Stage 01 step 8 becomes "run context-harvest with
   the `ai-refinement` profile." Stages 02 and 03 read the snapshot and log
   snapshot gaps instead of searching. This is the change that proves the
   design.
2. `documentarian` next: `doc-evidence-gatherer` keeps its modes as the
   harvest profile and emits its dossier in snapshot shape, or becomes a
   thin profile over this skill `[NEEDS INPUT: decide after step 1]`.
3. `accomplishments-digest`, `cab-change-manifest`, and `comms-builder`
   adopt the **snapshot format and freshness lines only.** Their gatherers
   keep their own boundaries and quality bars.

## Non-goals

- Not an elicitor, planner, drafter, or writer.
- Not a memory reader or writer for the setup profile (T2 owns that; this
  skill consumes the declared fields).
- Not a cross-session store. The snapshot travels through the user.
- No whole-mailbox, all-chats, or whole-site sweep, at any depth.
- Does not replace the verified or to-review gatherers in v1.

## Risks and guards

- **The flow library is in SharePoint too.** A harvest over SharePoint can
  return flow-lab's own files as "context." Exclude the library path from
  harvest scope in the agent setup.
- **Snapshot drift into truth.** A snapshot can harden stale facts. Guard:
  age is always shown, and facts keep their citations.
- **Memory leaking in as evidence.** Setup-profile content seeds scope and
  appears only as labeled assumptions, never as cited facts.
- **Skill text size on Copilot.** `[NEEDS INPUT: confirm the per-skill
  instruction limit]`. If tight, the skill text holds the method and the
  depth rules, and the harvest profiles stay in each HUB.

## Definition of done

Against a seeded test set (one engineering request with a SAD present, one
operations request with no runbook, one Solution Epic), a run passes when:

1. Scope is confirmed once before any search, and every widening is logged
   as a reopen.
2. Stages 02 and 03 run no new searches; any need beyond the snapshot
   appears as a snapshot gap.
3. Every snapshot source has both dates, a volatility class, and a
   `research_confidence` tag.
4. The missing runbook appears under unknowns, not filled in.
5. Deep Discovery is proposed, not run, for the Solution Epic.
6. A refresh re-reads only cited items and runs no search.
7. Started from a seeded open Outlook thread, the scope proposal names
   that thread first, and the user can drop it in the same reply.
8. Field coverage lists every required field of the chosen type, and each
   empty one is an explicit question, not a blank.
9. Nothing was written to any platform or to memory.
10. Live test on the Copilot agent, with a filled return slip, before any
   promotion (operator gate).

## Decision log seeds

- Ship as one shared skill, `ai-refinement` first; other flows adopt the
  snapshot format only until it proves out (operator decision 2026-12-12).
- Extract, don't invent: the core is `supporting_context_research`, moved
  out of Stage 01 into a shared skill.
- Freshness is displayed from sweep metadata and refreshed by targeted
  re-read; re-search happens only on a reopen.
- The snapshot stays in the conversation, not in memory.
- Host context (open mail thread, current Teams chat's meeting recap) is the
  first source, on operator direction 2026-12-12.
- Field coverage replaces word count as the harvest's readiness measure,
  on operator direction 2026-12-12.
