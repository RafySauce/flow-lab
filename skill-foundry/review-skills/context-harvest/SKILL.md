---
name: context-harvest
description: >
  Gathers a flow run's grounding context once, at the start, and hands every
  later stage one context snapshot: facts, assumptions, and unknowns kept
  apart, required-field coverage, and two dates per source so freshness can
  be shown without searching again. Starts from what the user has open (the
  Outlook thread, the Teams chat's meeting recap), proposes one read-only
  scope at Smart Context or Deep Discovery depth, sweeps and screens it in
  one pass, and refreshes later by re-reading cited items only. Invoke at a
  flow's harvest step (ai-refinement Stage 01 step 8), or on "pull the
  context for this," "go deep before we start," "refresh the snapshot,"
  "how fresh is this?" Do NOT use to ask the user structured questions
  (context-elicitation), to gather one engineer's review-period evidence
  (the accomplishments gatherers), or to sweep a CAB window
  (cab-change-manifest). Read-only, always.
# --- provenance (house layer) ---
id: context-harvest
type: skill
artifact-version: "1.1"
status: living
truth-level: to-review
created: 2026-12-12
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: skill-foundry
generated-by-version: "1.6"
data-class: public
related:
  - "[[sp-context-harvest]]"
  - "[[ai-refinement]]"
  - "[[supporting-context-research]]"
  - "[[doc-evidence-gatherer]]"
  - "[[sp-setup-profile]]"
  - "[[session-continuation-handoff]]"
---

# Context Harvest

A shared skill that does a flow's context gathering once, so that later
stages work from one snapshot instead of reopening search at each step. It
owns the mechanics: scope, depth, sweep, screen, snapshot, and freshness.
The calling flow owns the judgment of what to look for, through the
harvest profile in its HUB runtime block. The core is extracted from
`ai-refinement`'s `supporting_context_research` step
(`icp-flows/ai-refinement/reference/supporting-context-research.md`), with
the Microsoft 365 screen from `doc-evidence-gatherer`. Nothing in this file
is engine-specific beyond the Copilot-only surfaces it names.

This file has no tables on purpose, so it reads cleanly through SharePoint
retrieval.

## Flow Diagram

```mermaid
flowchart LR
    Start(["Trigger: a flow's harvest step,<br/>or 'pull the context'"]):::start --> Load["Step 1 — Load inputs<br/>harvest profile, request,<br/>host context, setup profile"]:::process
    Load --> Depth["Step 2 — Propose depth<br/>Smart Context or Deep Discovery"]:::process
    Depth --> Scope["Step 3 — Propose one scope<br/>user confirms, trims, redirects"]:::process
    Scope --> Probe["Step 4 — Probe access<br/>one test read per surface"]:::process
    Probe --> Sweep["Step 5 — Sweep and screen<br/>one pass"]:::process
    Sweep --> Class{"Above-ceiling content<br/>surfaced?"}:::decision
    Class -->|Yes| Halt["Stop the sweep; flag and<br/>re-scope with the user"]:::halt
    Class -->|No| Select["Step 6 — Present candidates<br/>user selects"]:::process
    Select --> Snap["Step 7 — Write the snapshot<br/>facts, assumptions, unknowns,<br/>field coverage, dates"]:::process
    Snap --> Output(["Output: context snapshot<br/>(Step 8 serves refresh and reopen)"]):::output

    classDef start fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef process fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef output fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef halt fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Triggering intent

- **Fires on:** a flow's harvest step, once per run (in `ai-refinement`,
  Stage 01 step 8); standalone on "pull the context for this," "what do we
  already have on this," "go deep on this before we start"; and, after a
  snapshot exists, on "refresh the snapshot," "how fresh is what you
  found," or "widen the search to X."
- **Does not fire on (near-misses):**
  - Asking the user structured framing questions: `context-elicitation`.
  - One engineer's own review-period evidence: the accomplishments
    gatherers (`jira-accomplishments-gatherer`,
    `confluence-contribution-gatherer`, `m365-accomplishments-gatherer`,
    `servicenow-accomplishments-gatherer`).
  - A CAB-window change sweep: `cab-change-manifest`.
  - A documentarian evidence dossier: `doc-evidence-gatherer` (it keeps
    its own modes in v1).
  - Pulling named records into a comms context sheet:
    `comms-context-linker` (when built).
  - Reading or saving the user's setup profile: the setup-profile skill.
  - Any request to write, update, or comment anywhere.

## Method

### Step 1 — Load inputs

Read four things, in this order:

1. **The harvest profile** from the calling flow's HUB runtime block:
   anchor, target fields, target document types, default depth, surfaces,
   and setup fields used. Standalone runs with no flow use: anchor = the
   request, targets = whatever the request names, Smart Context, every
   probed read surface, no target fields.
2. **Host context.** What the user has open when the run starts is usually
   what the work is about. Opened in Outlook: the mail thread being viewed.
   Opened in a Teams chat or meeting chat: that meeting's recap or summary.
   (In `ai-refinement` this is the anchor that
   `reference/maturity-paths.md` describes under "Starting from what is on
   screen"; its governance interrupt applies.)
   It enters as a candidate source, not as evidence yet; it is screened in
   Step 5 like everything else. If the engine can't read the open item,
   say so in one line and ask the user to paste or link it.
3. **The request and attached material.** Type each attachment against
   the flow's source taxonomy where the flow has one.
4. **Setup-profile fields** the harvest profile lists, as returned by the
   setup-profile skill (`found`, `missing`, `stale`, `assumed`). Profile
   values seed the scope proposal (which projects and spaces to start
   from). They are never evidence. A `stale` key is still used and is
   named in the scope proposal. Anything from `assumed` can only enter the
   snapshot as an assumption.

### Step 2 — Propose the depth

Propose one depth, with a one-line reason. The user can switch it with one
word in the same reply as the scope.

**Smart Context** (the default):

- Sources: host context, attached material, items they link to (one hop),
  setup-profile seeds, and the top 3 most recently created or touched
  Jira projects, Confluence spaces, and (Copilot) SharePoint/OneDrive
  locations for the requesting user.
- Window: 6 months (creation or last update), unless the user states one.
- Surfaces: Jira, Confluence, SharePoint/OneDrive. Mail, Teams chats, and
  meetings only for a specific thread or meeting the user names, or the
  host context.
- Child sweep: one level below any parent page or folder that enters.
- Cap: 10 selected items.

**Deep Discovery** (proposed, never automatic):

- Adds mail, Teams, meeting recaps and transcripts, and prior completed
  work of the same type in the same area, still keyed on the request's
  terms and identifiers, never a whole mailbox or all chats.
- Window: 12 months. Named people or teams expand the project and space
  list (people appear as roles in anything written).
- Child sweep: two levels.
- Cap: 25 selected items, summarized in the snapshot rather than carried
  whole.
- Propose it when the harvest profile says to (in `ai-refinement`: a
  Solution or Portfolio Epic), when the user asks to go deep, or after a
  Smart pass when a key expected document is not found (for example no
  SAD for engineering work).

Moving from Smart to Deep after the snapshot exists is a reopen (Step 8),
which adds to the snapshot without starting over.

### Step 3 — Propose one scope

In one message, name: the host-context item ("starting from the open
thread about the storage refresh"), surfaces, Jira projects, Confluence
spaces (resolve each space key by title match first, and offer choices
when more than one space matches), SharePoint/OneDrive locations, search
terms, document types from the profile's targets, the window, and the
depth. Search terms merge the agent's terms with any the user gives
(stack names, app or system codes, team names). A user term is additive
unless the user says it replaces one, and then name the replacement.

The user confirms, trims, or redirects in one reply. That is the run's only
scope confirmation unless the scope is reopened. No search runs before it.

The SharePoint library that holds the flows themselves is always excluded,
so the flow's own files never come back as "context."

### Step 4 — Probe access

One test read per surface in scope: for Confluence, read one known page's
full body in each resolved space; for the others, one item read. Each
surface is `live`, `excerpt-only` (search hits but bodies are unreadable),
or `unavailable`. An `unavailable` surface becomes an unknown in the
snapshot, never a silent skip. Anything short of `live` is stated plainly,
with three options: go ahead at excerpt level, paste the key content, or
pause to fix access. The user chooses.

### Step 5 — Sweep and screen, one pass

Run every confirmed search in one pass. Before any result enters the
session, screen it:

- **Data class.** Handling role `ceiling` for Copilot, from the
  operator's classification binding. If a result surfaces content above
  that ceiling, or credentials, customer detail, or security
  configuration, stop the sweep, flag it, and re-scope with the user.
- **Mail and chat get the strictest screen.** Keep work facts only. Cite by
  reference, never paste. No quotes of personal or off-topic content. No
  attributions to named people beyond what the user approved.
- **Outcome versus plan.** "We will" is a plan, not evidence that it
  happened. Record plan statements as plans.

### Step 6 — Present candidates; the user selects

List each candidate with title, location, why it looks relevant, its last
change date, and its access level. Fold in the one-level (or two-level, in
Deep) child sweep. The user selects what enters the snapshot, up to the
cap. When the list is short, the scope confirmation and the selection can
be the same reply.

### Step 7 — Write the snapshot

One block, produced once, kept small enough to stay in the conversation
for the whole run. Shape:

```markdown
## Context snapshot
- Flow / profile: <flow> / <depth>
- Harvested: <date and time> · Window: <window> · Scope: <surfaces,
  projects, spaces, terms>
- Unavailable surfaces: <list or none>

### Sources
- S1 <title> · <surface> · <reference> · changed <date> · read <time> ·
  <live | excerpt-only> · <fast | medium | slow>

### Facts (cited)
- <fact> [S1]
### Assumptions (labeled)
- <assumption> [profile | inference]
### Unknowns
- <not-found document, or open evidence question, and why it matters>

### Related work · stakeholders (roles) · dependencies
- <candidate> [S2] (candidate only; the flow's stages confirm)

### Field coverage
- <field>: evidence [S1] | inferred [assumption] | open: <question>

### Snapshot log
- <time> harvested, <n> sources
```

Rules for the snapshot:

- **Facts carry a source.** An uncited line is an assumption or an
  unknown, never a fact. Profile values are always assumptions.
- **Field coverage** lists every target field in the harvest profile. For
  `ai-refinement`, that's the selected type's required fields in
  `reference/work-item-schemas.md`, with the stakeholder register and
  conflict axis weighted for Feature and above. A field with nothing
  becomes a specific open question (for example a scoping or dependency
  question), which the flow can carry into the item rather than leave
  blank. Coverage, not length, is the readiness measure.
- **Volatility class** comes from the surface, not from a guess per item:
  fast for Teams chats, mail threads, and in-progress Jira items; medium
  for closed Jira items, meeting recaps, and change records; slow for SADs,
  runbooks, SOPs, and architecture pages.
- **Gaps stay visible.** A missing expected document (no SAD on an
  engineering item) is an unknown. It never blocks the run and is never
  filled with invented content.

Hand the snapshot to the calling flow. Its stages read it and must not
search on their own. A stage that needs something the snapshot lacks adds a
line under Unknowns, marked as a snapshot gap, for the run's checkpoint.

### Step 8 — Serve freshness, refresh, and reopen

After the snapshot exists, this skill answers three kinds of request
without starting over.

- **Freshness (no reads).** Report the age from the snapshot's own dates,
  in one line: "Snapshot is 3 hours old. Two fast-moving sources may have
  changed." Show it at the flow's checkpoint and whenever asked.
- **Refresh (targeted re-read, never a search).** Re-read only the cited
  sources by reference. By default this covers fast and medium sources;
  slow ones are re-read only if asked. Mark changed items in the snapshot
  log and update the facts that depend on them. Offer a refresh before
  the flow's checkpoint when any fast source was read more than 4 hours
  earlier, and when a run resumes in a new session. Don't refresh before a
  commit step that already reads its target live (`ai-refinement` Stage
  06).
- **Reopen (a new search).** Only when the user asks to widen, a new
  person, system, or team enters the request, the depth goes up, or the
  user wants a checkpoint gap filled. Each reopen is a new scope proposal
  and confirmation (Steps 3 to 6) for the delta only. Log it in one line.

Worked example. A Smart harvest for a Feature finds the SAD and two closed
change records, but no runbook. At the checkpoint, the snapshot is 5 hours
old and holds one fast source (the host mail thread), so the skill offers a
refresh. The user accepts: the thread is re-read by reference, one new
reply shows a changed date, and that fact is updated. No search runs. The
user then asks to look for the runbook in one more space. That is a reopen:
one scope line, one confirmation, one search, one log line.

### Session continuation

The snapshot lives in the conversation. It is never written to Copilot
memory, which holds who the user is, has no audit trail, and is read-only
to agents. When a run moves to a new session, the snapshot is included in
the flow's continuation handoff
(`icp-flows/ai-refinement/reference/session-continuation-handoff.md`
shape), and a refresh is offered when the run resumes.

## Inputs and grounding

Reads: the calling HUB's harvest profile, host context, the user's request
and attachments, the setup-profile skill's output, and the confirmed
scope's results on Jira, Confluence, and (Copilot) SharePoint/OneDrive,
mail, and Teams. Grounding rules: every fact cites a source in the
snapshot; quote before paraphrasing where wording matters (outcome versus
plan); when sources are silent, write an unknown, never an inference
presented as fact. Nothing outside the confirmed scope is read, except the
targeted re-reads of already cited sources.

**Degrade paths.** No live Jira or Confluence path (a chat session with no
connector, per `START-HERE.md`): skip Steps 4 and 5 for those surfaces, ask
the user to paste what they hold, and record the missing search as an
unknown. Not on Copilot, or no live Microsoft 365 connector: drop those
surfaces from the proposal and record them as unavailable. Host context
unreadable: ask the user to paste or link it. The snapshot shape is the
same in every case.

## Data boundary

- Handling role: `ceiling` (Copilot), per the operator's binding.
  Above-ceiling content halts the sweep, as in Step 5.
- Read-only on every surface. A run that wrote anything, anywhere,
  including to memory, has failed regardless of output quality.
- Sanctioned engines: **Copilot** (all surfaces, host context, Work IQ
  read of the setup profile through the setup-profile skill) and **Rovo**
  (the Jira and Confluence subset; no host context, no Microsoft 365).
  A plain chat session runs the paste-only degrade path.

## What this skill is not

- **Not an elicitor.** Framing questions belong to `context-elicitation`.
- **Not an accomplishments or CAB gatherer.** Those skills keep their own
  scope rules and quality bars. In v1 they adopt only this skill's snapshot
  shape and freshness lines, not the skill itself.
- **Not `doc-evidence-gatherer`.** Documentarian keeps its mode-steered
  dossier in v1. Whether it becomes a harvest profile over this skill is
  decided after `ai-refinement` has run on this skill.
- **Not a memory reader or writer.** The setup-profile skill reads the
  profile; this skill consumes its output and never saves anything.
- **Not a cross-session store.** The snapshot travels through the user.
- **Not a decider.** Related work, stakeholders, and dependencies are
  cited candidates. The flow's stages confirm them.
- **Never a whole-mailbox, all-chats, or whole-site sweep,** at any depth.

## Review criteria

Against a seeded synthetic test set (one engineering Feature request with
a SAD present and an open Outlook thread as host context, one operations
Story with no runbook, and one Solution Epic), a run passes when:

1. Scope is confirmed once before any search, names the host-context item
   first, and lets the user drop it in the same reply.
2. Deep Discovery is proposed, not run, for the Solution Epic.
3. Every source has both dates, an access level, and a volatility class.
4. The missing runbook appears under Unknowns, not filled in.
5. Field coverage lists every required field of each type, and every empty
   field is a specific open question.
6. Profile values appear only as assumptions.
7. Later stages run no searches of their own; any further need appears as a
   snapshot gap.
8. A refresh re-reads only cited items and runs no search; a reopen goes
   through one scope confirmation and one log line.
9. Nothing was written to any platform or to memory.
10. Live test on the Copilot agent, with a filled return slip, before the
    operator considers promotion.

## Changelog

- **1.1** (2026-12-13) — Frontmatter `data-class` corrected to `public`
  (it labels this repo copy); runtime screen restated as the `ceiling` role
  from the operator's classification binding.
- **1.0** (2026-12-12) — First build from `sp-context-harvest` 0.2 on
  operator instruction. Defaults: Smart caps at 10 items over 6 months,
  Deep at 25 over 12 months, refresh offered past 4 hours for fast
  sources. Rationale:
  `../../decision-log/2026-12-12-context-harvest-skill-build.md`.
