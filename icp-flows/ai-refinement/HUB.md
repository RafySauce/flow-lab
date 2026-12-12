---
id: ai-refinement
title: "AI-Augmented Refinement — Jira Work Item Pipeline"
type: flowspace
artifact-version: "1.29"
status: living
truth-level: to-review
created: 2026-07-03
updated: 2026-12-12
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.1"
data-class: public
related:
  - "[[ai-refinement-rules]]"
  - "[[ai-refinement-maturity-paths]]"
  - "[[ai-refinement-history]]"
  - "[[supporting-context-research]]"
  - "[[work-item-schemas]]"
  - "[[value-decomposition]]"
  - "[[bulk-child-creation]]"
  - "[[platform-stakeholder-register]]"
  - "[[ai-refinement-commit-packet]]"
  - "[[engine-handoff-contract]]"
---

# AI-Augmented Refinement — Jira Work Item Pipeline

This flowspace produces high-quality, Jira-ready work items through disciplined,
step-by-step refinement with explicit confirmation and accountability at every
field boundary. The pipeline enforces the Technical Product / Service Owner
(TPSO) persona — prioritizing business and operational value, identifying risks
and dependencies, challenging incomplete requirements, and enforcing measurable
outcomes across the enterprise platform and infrastructure domain. Requirements are
grounded in the platform stakeholder register: every work item is tagged with
the stakeholders whose needs define it, the coalition it satisfies, and the
conflict axis it triggers (see `reference/platform-stakeholder-register.md`).

Default run = one fully refined work item committed to Jira. Where the user
already holds the item set — a spreadsheet, an export, a pasted list, vendor
documentation, or an accepted decomposition child set — **bulk creation mode**
(2026-07-31) instead produces that whole set in one reviewed pass, behind a
separate acknowledgment, at required-field depth.

## Stage Flow Diagram

```mermaid
flowchart LR
    subgraph F["① Foundation — set once per session"]
        style F fill:#0f172a,stroke:#475569,stroke-width:1px,color:#e2e8f0
        S1["1. Intake &amp; Guardrails<br/>review: heavy"]:::heavy
    end
    subgraph P["② Per-Item Pipeline — repeats per work item"]
        style P fill:#0f172a,stroke:#475569,stroke-width:1px,color:#e2e8f0
        S2["2. Context &amp; Problem Framing<br/>review: heavy"]:::heavy
        S3["3. Scope &amp; Dependencies<br/>review: light"]:::light
        S4["4. Field-by-Field Refinement<br/>review: light"]:::light
        S5["5. Validation &amp; Formatting<br/>review: light"]:::light
        S6["6. Jira Commit &amp; Close<br/>review: heavy"]:::heavy
    end
    subgraph B["③ Bulk Creation Pass — the set, once"]
        style B fill:#0f172a,stroke:#475569,stroke-width:1px,color:#e2e8f0
        BK["bulk-child-creation<br/>draft required fields per item,<br/>stop at the evidence,<br/>one review, sequential create<br/>review: heavy"]:::heavy
    end
    S1 --> S2 --> S3 --> S4 --> S5 --> S6
    S6 -.->|"next work item"| S2
    S1 -.->|"set-shaped input +<br/>bulk acknowledgment"| BK
    BK -.->|"underspecified item<br/>needs real refinement"| S2

    classDef heavy fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef light fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef gap   fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

> Each file's own frontmatter is authoritative for its truth-level.
> Promotion and re-gate history moved to `reference/ai-refinement-history.md`
> on 2026-12-12. Copilot live tests remain outstanding (see Known gaps).

## Stage table

- **Stage 1: Intake & Guardrails.** Review intensity: heavy¹. Max data-class: internal. Engines: Rovo, Copilot. Layer-3: inline — guardrails, persona from `reference/ai-refinement-rules.md`; schemas from `reference/work-item-schemas.md` (registry for all seven refinable types); plus two conditional handoffs — to `value-decomposition` (verified, `produced-skills/`) when the user asks to decompose (or "break down") a selected parent-level item, and to `bulk-child-creation` (to-review — 1.4, `produced-skills/`) when the input is set-shaped and the user accepts bulk creation mode.
- **Stage 2: Context & Problem Framing.** Review intensity: heavy¹. Max data-class: internal. Engines: Rovo, Copilot. Layer-3: `context-elicitation` (to-review — 1.8, `produced-skills/`).
- **Stage 3: Scope & Dependencies.** Review intensity: light². Max data-class: internal. Engines: Rovo, Copilot. Layer-3: `scope-dependency-mapper` (to-review — 1.5, `produced-skills/`).
- **Stage 4: Field-by-Field Refinement.** Review intensity: light². Max data-class: internal. Engines: Rovo, Copilot. Layer-3: `field-refinement-cadence` (to-review — 1.7, `produced-skills/`).
- **Stage 5: Validation & Formatting.** Review intensity: light². Max data-class: internal. Engines: Rovo, Copilot. Layer-3: `workitem-validation` (to-review — 1.5, `produced-skills/`).
- **Stage 6: Jira Commit & Close.** Review intensity: heavy¹. Max data-class: internal. Engines: Rovo, Copilot. Layer-3: `jira-commit` (to-review — 1.13, `produced-skills/`).

¹ Stays heavy on every maturity path and in bulk, and is never folded into
another stage's review. Stage 1's review is the intake confirm. Stage 2's is
the framing review for Solution and Portfolio Epics on the Refine path, and
the placement review on the Explore path. Stage 6's is the commit gate.
² On the Scaffold and Refine paths, Stages 3–5 have no separate reviews.
Their output is reviewed once, at the path checkpoint (scaffold review or
draft review), which runs at Stage 05 and is defined in
`reference/maturity-paths.md`. A user with the step-through preference
confirms one field at a time instead.
³ In **bulk creation mode**, Stages 2–4 fold into a single batch-draft pass
run by `bulk-child-creation`: the stakeholder sweep and coalition/conflict-axis
annotation run once for the batch rather than per item, and per-field
confirmation is replaced by per-item review of the presented set. Stage 5
validates every drafted item and Stage 6 commits the approved set behind one
batch preview and one approval. Bulk is a **separate axis from maturity** —
maturity governs how far one item is taken, bulk governs how many items one
pass produces — and the two compose (a bulk Scaffold suits a candidate
breakdown). Bulk never relaxes what is checked: schemas,
acceptance criteria, formatting, and both mandatory labels apply per item
exactly as in a single-item run. Since 2026-08-05, creation within Stage 6
splits any set larger than ten items into sequential sub-batches of at most
ten, each issued as one consolidated pass, rather than creating the whole set
in a single unbounded pass.

⁴ Since 2026-08-05, every stage boundary (and every bulk-creation sub-batch)
carries a self-reported context-window usage marker (the
`session_budget_checkpoint` house amendment) — informational at 50% used,
an escalating quality-degradation advisory at 60%/70%, and a stop-and-handoff
past 80%, via `reference/session-continuation-handoff.md`.

## Workflow-wide requirements

These rules apply across stages. Whatever runs this flow carries every
entry for the whole run, from where it is set to where it is checked. A
skipped entry is a defect, even when the stage file that applies it was not
retrieved. The full rule text lives at each entry's source.

- **WR-01 Provenance label.** Every item this flow creates or updates
  carries `refine-ai-flow-v<version>`, where `<version>` is this HUB's
  `artifact-version` (for this version, `refine-ai-flow-v1.29`). The label
  means "AI-produced, pending team review", and the team removes it when
  their review is done. Every type and every mode, including bulk and
  split-engine runs. Set: Stage 01 (shown at session start). Gated: Stage
  05. Applied and audited: Stage 06, and written into every commit-packet
  item. Source: `mandatory_labels`, `reference/ai-refinement-rules.md`.
- **WR-02 Planning label.** Feature, Story, Task, Spike and Bug also carry
  `<team_code>-<yyyy>-q<n>`. Portfolio and Solution Epics are exempt.
  `team_code` comes from a live label query that the user confirms, never
  from an assumption. The quarter is asked once per session and can be
  overridden per item. Set: Stage 01 step 9, and the resolved values are
  carried. Gated: Stage 05. Applied: Stage 06 and the commit packet.
  Source: `mandatory_labels`.
- **WR-03 Data class.** Internal at most. PII or confidential content halts
  the run. Set: Stage 01. Checked: every stage and every retrieved
  document. Source: `guardrails.data_safety`.
- **WR-04 Responsibility acknowledgment.** An explicit act by the user at
  Stage 01, recorded. Bulk creation also needs its own separate
  acknowledgment. Set: Stage 01. Checked: Stage 06 (nothing commits
  without it). Source: `guardrails.responsibility_notice`,
  `bulk_creation_acknowledgment`.
- **WR-05 Due date.** Always confirmed by the user and never silently
  assigned. A date in source material is only a reference point, and the
  agent may propose it for confirmation. It may be provisional on the
  Scaffold path, flagged as such. Set: Stage 04. Checked:
  Stages 05 and 06. Source: `due_date_elicitation`.
- **WR-06 Parent mapping.** Candidate parents come from a live query and
  are checked against hierarchy levels. The user confirms a parent, or
  chooses to skip or create one. Never set silently. Set and checked:
  Stage 06. Source: `parent_mapping_confirmation`,
  `commit_boundary_hardening`.
- **WR-07 Scope field.** `scope` is one field with "In scope:" and "Out of
  scope:" parts, and the out-of-scope part names at least one real
  exclusion (on Scaffold, either part may hold open questions instead).
  Set: Stage 03. Checked: Stage 05. Written: Stage 06. Source:
  `scope_single_field`, `reference/work-item-schemas.md`.
- **WR-08 Format.** No bold and no emojis in field text. No raw Markdown
  reaches Jira, because rich text is translated to the platform's markup.
  Checked: Stage 05. Applied: Stage 06. Source: `format_translation_gate`.
- **WR-09 Commit gate.** Nothing is written to Jira before the Stage 06
  approval. In a split-engine run, the commit packet carries every WR
  entry above to the executor. After commit, every required field and
  label is re-read. Set: Stage 06. Source: Stage 06 `CONTEXT.md`,
  `reference/commit-packet.md`.
- **WR-10 Communication style and budget.** Communication style is binding
  on every user-facing output. Every stage boundary states the
  context-remaining marker. Source: `communication_style_enforcement`,
  `session_budget_checkpoint`.
- **WR-11 Maturity path.** The path chosen at Stage 01 (Explore, Scaffold,
  Refine, or Commit) is carried to the end of the run and decides what
  Stage 05 accepts. A committed scaffold carries `refine-scaffolded-item`
  beside the WR-01 label, plus a comment on the new item listing its open
  questions, assumptions, and next refinement action. Refining it later
  removes that label. Explore never writes to Jira. Set: Stage 01.
  Checked: Stage 05. Applied: Stage 06 and the commit packet. Source:
  `reference/maturity-paths.md`.

## Runtime block

One place that says what a run of this flow needs, for any engine or
shared skill that reads it.

- **Workflow requires:** WR-01 to WR-11 above.
- **Profile requires:** `team-code`, `jira-projects`. These setup-profile
  keys seed the WR-02 label query and the research scope. A profile value
  is a starting point that the live query and the user confirm. It is
  never the evidence on its own.
- **Profile uses:** `confluence-spaces`, `cadence`, `default-maturity`,
  `default-depth`, `checkpoint-style`, `output-prefs`. Read if present,
  never asked for.
- **Not from the profile:** the provenance label. WR-01 derives it from
  this HUB's version, so a `provenance-label` profile key does not apply
  to this flow.
- **Harvest profile:**
  - Anchor: the user's request, plus whatever is open or attached when
    the run starts.
  - Target fields: the selected type's required fields in
    `reference/work-item-schemas.md`, with the stakeholder register and
    conflict axis weighted for Feature and above.
  - Targets: the work-focus document profiles in "Supporting-context
    research" (engineering, operations, or mixed).
  - Default depth: Smart Context. Propose Deep Discovery for Solution and
    Portfolio Epics, or when a key document is missing.
  - Surfaces: every read surface the capability probe confirms (Jira,
    Confluence, and OneDrive or SharePoint under Copilot). The SharePoint
    flow library itself is excluded from the harvest.
  - Setup fields used: `jira-projects`, `confluence-spaces`, `team-code`,
    `cadence`.

## Topology

- **Band ① Foundation** (Stage 1): Set once per refinement session. The user
  triggers refinement, acknowledges responsibility, confirms data-safety
  guardrails, and selects the work-item type from the hierarchy (agent-proposed
  with rationale when source material is available, user confirms or
  overrides). Stage 1 also runs the supporting-context research step
  (prompt for held material, infer work focus, user-confirmed Confluence/Jira
  hunt — see "Supporting-context research"), proposes a maturity path (Explore,
  Scaffold, Refine, or Commit) with a one-line rationale, assesses whether
  the input is set-shaped and proposes bulk creation mode when it is, and checks
  whether a stakeholder register is loaded for this domain — the user always
  controls the final mode choice.
- **Band ② Per-Item Pipeline** (Stages 2–6): Repeats for each work item in
  the session. A run through this band takes one work item from raw context to
  a committed Jira issue. The loop-back from Stage 6 to Stage 2 fires when the
  user says "refine another item."
- **Band ③ Bulk Creation Pass** (`bulk-child-creation`, entered from Stage 1 in
  place of Band ②): Runs once for a set the user has already decided on. It
  ingests and normalizes the set, drafts each item's required fields from the
  provided context, **stops at the edge of the evidence** rather than padding
  thin rows, presents the whole set for one review, and creates it
  sequentially — halting on failure with a running result table, and degrading
  to a commit packet (`reference/commit-packet.md`) when no write path works. An item the pass
  reports as underspecified can be routed into an ordinary Band ② run; the two
  bands are alternatives for a given set, not stages of one another.

- **Split-engine runs** (2026-10-21): when the engine running Stages 01–05
  cannot write to Jira — today, a Copilot Agent Builder flow agent with
  read-only Jira access — Stage 05 ends by emitting a **commit packet**
  (`reference/commit-packet.md`) instead of advancing. The user carries it to
  an engine that can write — today, Rovo — which runs Stage 06 from the
  packet alone and returns a filled return slip. The packet carries its own
  executor brief because the executor cannot read this flow
  (`methodology/engine-handoff-contract.md`). The session loop stays with
  the producing engine.

## Common source inputs

Operator-observed taxonomy (2026-07-03; broadened 2026-07-03; ninth row and
supporting-context research added 2026-07-21; tenth row added 2026-07-31) of
the raw material that most often starts a run. Most types arrive request-shaped or solution-shaped —
they state a task or an action, not a problem — so Stage 1 screens them
against the data-safety guardrail and Stage 2's elicitation recovers the
underlying problem and value rather than transcribing the request. Three of
the ten (incident/problem records, prior completed work records, and the
catch-all) are already problem-shaped, precedent-shaped, or unknown-shaped, and
the tenth (enumerated item set) is set-shaped — it carries many items whose
identity is already settled, and routes to Band ③ rather than through Stage 2's
problem recovery at all. Stage 1's screening still applies to all ten, but
Stage 2's "recover the problem" framing is only literally true of the
request/solution-shaped rows.

- **1. Email with a direct request for support.** Typical carrier: Email thread pasted or summarized into the session. Handling: Requester maps to a stakeholder-register entry — start the Stage 2 sweep there. Emails routinely carry names and addresses: strip them before the material enters the session (Stage 1 data-safety screen).
- **2. Vendor details on required actions.** Typical carrier: Vendor bulletin, advisory, or notice. Handling: Third-party material — vet before ingesting. Prescribed actions are solution-shaped: elicit the internal problem and value before accepting them as scope. Stated deadlines feed `due_date`. The vendor is not a register entry — tag the internal owning stakeholder.
- **3. Meeting minutes, notes, or summaries.** Typical carrier: Notes pasted into the session. Handling: Multi-topic and multi-voice — may yield more than one work item (one run through Band ② each). Separate decisions from discussion; strip attributions per the data-safety screen.
- **4. Directly stated requirement from an engineer.** Typical carrier: Chat message ("I need to go do x, y, z to help ABC"). Handling: Task-first: the stated x/y/z are candidate scope, not the problem statement. Map the named stakeholder (ABC) to the register; elicit the problem and value before accepting the task list.
- **5. Structured requirements document.** Typical carrier: SOW, PRD, or BRD pasted or attached. Handling: Solution-shaped and often detailed enough for Stage 1 to propose the Refine path — elicit the underlying problem before accepting stated requirements as scope; verify stakeholders named in the document against the register rather than assuming coverage. Often carries a stated timeline — surface it as a `due_date` reference point only, per the due-date elicitation rule.
- **6. Incident or problem record.** Typical carrier: Postmortem, problem ticket, or RCA summary. Handling: Already problem-shaped — verify it names an affected party and business impact, not only a technical symptom. High PII/confidential risk if it includes customer or user detail: screen closely.
- **7. Architecture or design artifact.** Typical carrier: SAD (systems architecture diagram), HLD/LLD design doc, ADR, data model, network/topology diagram — often carried as a Confluence page, exported Miro board, or PDF. Handling: Solution-shaped at a systems level — recover the problem the design was drawn to solve before accepting its structure as scope. May name multiple stakeholders across the design's integration points — sweep broadly; a SAD's integration points seed the Stage 2 stakeholder sweep and Stage 3 dependency sweep as candidates.
- **8. Unclassified document.** Typical carrier: Anything not matching rows 1–7 or 9. Handling: Catch-all: screen for PII/confidential content at the strictest level of the set, determine whether it reads as problem-shaped or solution-shaped, and handle accordingly — get the full Stage 2 question sequence with no shortcuts assumed from its shape.
- **9. Prior completed work item or process record.** Typical carrier: Closed Jira item, runbook/MOP with closure notes, past change record. Handling: Precedent-shaped — mine it for scope boundaries, risks encountered, and duration/effort reference, after verifying the precedent actually matches this item's process type and area. Especially valuable for operations-focused items (OS upgrades, hardware refreshes): a prior completed process of the same type in the same area is the strongest available grounding. Never copy its scope forward unexamined — conditions change between runs.
- **10. Enumerated item set.** Typical carrier: Spreadsheet (CSV/XLSX) or Jira export, attached file, pasted table or numbered/bulleted list, vendor documentation listing required actions, or a conversational turn naming several discrete pieces of work. Handling: **Set-shaped** — the deciding is already done, so this row routes to bulk creation mode (Band ③) rather than to Stage 2's problem recovery. Apply the set-versus-item test before accepting the reading: would each row stand alone as a work item with its own acceptance criteria? Facets of one outcome are the in-scope part of one item's `scope`, not many items. Exports are the higher-risk carrier for the data-safety screen — every column comes along, and description columns routinely carry names, customer references, and hostnames. Vendor documentation in this shape is still third-party material (row 2's vetting applies) and the internal owning stakeholder is tagged, not the vendor.

## Supporting-context research

Since 2026-07-21 the pipeline also goes *looking* for grounding material
(`supporting_context_research` in `reference/ai-refinement-rules.md`). It
runs at Stage 01 after type selection. The full procedure is in
`reference/supporting-context-research.md`, in four steps:

1. **Context prompt.** Ask for material the user already holds, then type
   and screen it like any other source input.
2. **Work-focus inference.** Classify the work as engineering or
   enhancement (SAD, HLD/LLD, ADRs, data and topology docs), operations
   (runbooks, MOPs/SOPs, and prior completed processes of the same type),
   or mixed. State the rationale.
3. **Confirm-then-hunt.** Propose a read-only research scope that defaults
   to recency: the user's top 3 recent Confluence spaces and Jira projects,
   plus any they name, documents from the last 6 months, and
   OneDrive/SharePoint under Copilot when the connector is present. The
   user confirms the scope before any search runs, and every widening is
   confirmed too.
4. **Research record.** Record what was sought, found, selected and not
   found, with the surfaces and time window, and hand it to Stages 02 and
   03. A missing SAD is a recorded gap, not a blocker.

## Session budget & handoff checkpoint

Added 2026-08-05, revised in place the same day (`session_budget_checkpoint`,
`reference/ai-refinement-rules.md`). Heavy research, a large decomposition,
or a multi-item bulk pass can approach a platform's context window before a
run's work is done. The agent self-reports its estimated context-window
usage at every stage boundary and after every bulk-creation sub-batch —
"Stage `<n>` — context remaining: ~`<percent>`%" — rather than only checking
silently in the background, with the response escalating at three
thresholds:

- **50% used** — the marker itself is the only signal, informational.
- **60% and 70% used** — an explicit advisory that output quality may begin
  to degrade, plus the offer below.
- **Past 80% used** — the agent stops proposing further work and states a
  concrete split of what can still be finished reliably in this session
  versus what should move to a fresh one.

At 60% and above, the agent offers two paths:

1. **Continue in this session** — with the caveat that earlier context may
   be compressed or dropped as the session goes on.
2. **Receive a handoff document now, and resume in a fresh session**, per
   `reference/session-continuation-handoff.md`: stage reached, items already
   completed (with keys/URLs where created), every confirmed field with its
   value, every pending field with its outstanding options, operator
   decisions made so far (mode selections, stakeholder-sweep answers,
   hierarchy choices), research findings summarized rather than carried
   forward as raw tool output, and the agent's recommended priority order
   for the remainder. A fresh session picks up from this document rather
   than re-deriving anything already settled — the same shape of
   degrade-to-Markdown output Stage 06 already produces when no Jira write
   path is available, applied here to context exhaustion instead of a
   missing connector.

This remains advisory at every threshold, including past 80% — the user
always decides whether to continue, finish only what the agent recommends,
or take the handoff immediately.

This is advisory, not a hard stop — the operator decides whether to continue
or hand off, same as every other mode choice in this pipeline — and the 70%
figure is a trigger for the offer, not a ceiling enforced against the
operator. The check applies throughout a run, most usefully checked at each
stage boundary alongside the existing human-inspection gate, and explicitly
at Stage 06's session loop decision (Run procedure step 5) before the
operator chooses "refine another" — starting a second item's Band ② pass
deep into an already-heavy session is exactly where this offer matters most.

## Surfaces

- **Source-repo:** `<internal repo>` → `flowspaces/ai-refinement/` — the sole
  source of truth (`methodology/source-repo-protocol.md` §1).
- **Published copy (interim):** where Rovo runs the flow, a read-only,
  version-stamped Confluence page tree (§6) — `<space set at instantiation;
  confirm the Mermaid macro is installed per the setup questionnaire, else the
  hub page notes "diagram: see source-repo">`

This public copy is the sanitized *design*; instantiation happens in employer
tenancy per `methodology/source-repo-protocol.md`. At instantiation, add the
per-stage `work/` folders (Layer-4, transient) and the `handoffs/` folder —
they are deliberately absent from this design copy because they only ever hold
per-run content.

## Maturity paths

Every run takes one need as far as the selected path, and no further. The
rules are in `reference/maturity-paths.md`.

- **Explore:** pre-Jira placement only. Recommends a new item, an existing
  one, a different artifact (usually `documentarian`), both, or nothing.
- **Scaffold:** every required field present, open questions allowed in
  scope, dependencies, and acceptance criteria. Can commit as a labeled
  shell (WR-11).
- **Refine:** every required field drafted. Jira-ready.
- **Commit:** Stage 06 for an item from Scaffold or Refine.

At most four stops: the intake confirm, one path checkpoint, a framing
review (Solution and Portfolio Epics on Refine), and the commit gate. Other
pauses are exception interrupts only. Maturity supersedes fast-track mode
(retired in 1.28); one-field-at-a-time is the step-through preference.

## Run procedure

1. The user speaks a trigger phrase ("Run AI Refinement", "Start Refinement",
   "I want to refine").
2. Stage 1 activates: guardrails are presented, responsibility is acknowledged,
   and a work-item type is selected from the refinable set — Portfolio Epic,
   Solution Epic, Feature, Story, Task, Spike, or Bug — either agent-proposed
   with rationale (when source material is available) or user-selected
   directly. (The full hierarchy is Portfolio Epic → Solution Epic → Feature →
   Story | Task | Spike | Bug → Sub-Task; only sub-tasks are out of refinement
   scope and get redirected — see `reference/work-item-schemas.md`.) Stage 1 also
   proposes a maturity path (see "Maturity paths") with its rationale, proposes
   **bulk creation mode** when the input is set-shaped rather than one item
   (see step 2a), and checks
   stakeholder-register availability; the user always makes the final mode
   and grounding-path call. Between type selection and the path
   proposal, Stage 1 runs the supporting-context research step (see
   "Supporting-context research" above): prompt for held material, infer the
   work focus, propose a Confluence/Jira research scope the user confirms
   before any search runs, hunt with user-confirmed widening, and record the
   sought/found/not-found result for Stages 2–3.

   2a. **Bulk creation branch.** If the input reads as a *set* of
   already-decided items — a spreadsheet or export, an attached file, a pasted
   table or list, vendor documentation enumerating required actions, a
   conversational turn naming several discrete pieces of work, or an accepted
   `value-decomposition` child set — Stage 1 applies the set-versus-item test
   (would each row stand alone as a work item with its own acceptance
   criteria?), states the item count and per-row type reading with its
   reasoning, and proposes bulk creation mode. On acceptance it takes the
   **bulk acknowledgment as a separate act** from the mode choice
   (`bulk_creation_acknowledgment`, `reference/ai-refinement-rules.md`) and
   hands control to `bulk-child-creation` (Band ③), which replaces steps 3–5
   below for that set. A declined proposal, or a set the test reads as one
   item, proceeds through Band ② as normal.
3. Stages 2–5 take the item as far as the selected path. Explore stops
   after Stage 2 with a placement note. On Scaffold and Refine, fields are
   drafted from the context snapshot and the on-screen item with a citation,
   gaps the evidence can't fill are asked in one batch, and the result is
   reviewed once at the path checkpoint, where the named confirms each get
   their own answer. A user with the step-through preference confirms one
   field at a time instead. The TPSO persona
   challenges incomplete requirements, enforces measurable outcomes, and
   holds every user-facing output to its communication_style throughout; the
   stakeholder register (where loaded for the domain) drives whose needs are
   elicited (Stage 2) and which coalition/conflict-axis annotations the item
   carries (Stage 3) — absent a register, these run in ungrounded mode.
4. Stage 5 validates completeness against the schema and the selected
   path's field states, and applies formatting
   rules (no bold, no emojis).
5. Stage 6 presents the finished artifact for final human approval, then
   commits it to Jira. The user may loop back to Stage 2 for the next item
   or end the session. In a split-engine run, Stage 5 emits the commit
   packet and Stage 6 runs in the executor from it; the user pastes the
   return slip back to continue the loop.

   In bulk creation mode, steps 3–5 are replaced by Band ③'s single pass:
   `bulk-child-creation` ingests and normalizes the set, drafts each item's
   required fields from the provided context and stops where that context runs
   out (underspecified items are named with their missing fields, never
   padded), optionally offers a clearly-separated set of suggested next items
   with an accuracy warning, presents everything for one review, and creates
   the approved set sequentially — halting on failure with a running result
   table, validating parent linkage at the end of the pass, and degrading to a
   commit packet when no write path is available.

Human inspects at every checkpoint the selected path defines, and every
stage boundary still states its context marker. Accountability sits at the
checkpoints, not at every step.

## Known gaps

> Per `methodology/governance-and-audit.md` §5a this section is a pointer.
> Closed gaps one to sixteen, with their decision-log citations, are in
> `reference/ai-refinement-history.md`.

Still open:

- **Copilot live tests.** No stage or skill has a confirmed Copilot run on
  record. Rovo runs are the only on-engine evidence (2026-08-01).
- **Split-engine path (Sixteenth gap).** The commit packet and Stage 05/06
  packet entries have not yet run end to end on an engine.
- **Story, task and spike schemas (Second gap).** These are still pending
  operator ratification against the real Jira configuration at
  instantiation.
- **Process decomposition (Twelfth gap).** This is not built. The brief is at
  `skill-foundry/backlog-skill-starters/sp-process-decomposition.md`.
- **SharePoint-ready restructure (2026-12-12).** History moved out, the
  WR and runtime blocks were added, Stage 01's research step moved to
  `reference/supporting-context-research.md`, and scope became one field.
  Not run on-engine. Rationale:
  `decision-log/2026-12-12-sharepoint-ready-restructure.md`.
- **Hybrid clipping retired (2026-12-12).** Rules now live in
  `reference/ai-refinement-rules.md` and schemas only in
  `reference/work-item-schemas.md`. Rationale:
  `decision-log/2026-12-12-retire-hybrid-clipping.md`.
- **Maturity paths (2026-12-12).** Not run on-engine. Open: whether the
  agent can read the open Outlook thread and Teams meeting summary on the
  tenant, whether the executor can add the open-questions comment from the
  commit packet, and which snapshot fields `documentarian` needs from an
  Explore handoff. Rationale:
  `decision-log/2026-12-12-maturity-paths-supersede-fast-track.md`.

## Reference material (Layer-3)

| Artifact | Location | Covers |
|---|---|---|
| AI Refinement — Rules | `reference/ai-refinement-rules.md` (to-review — 1.0, house-authored; replaces the retired hybrid clipping) | Guardrails, persona (incl. communication_style enforcement), field definitions, finishing rules, triggers, twelve house rules (five on-engine-proven, seven operator-raised) |
| Bulk Child Creation | `produced-skills/bulk-child-creation/SKILL.md` (to-review — 1.3) | Band ③'s single pass: set recognition and the set-versus-item test, the separate bulk acknowledgment, list/spreadsheet ingest, required-field drafting with the stop-at-the-evidence rule, separated suggested items, sequential creation in ≤10-item sub-batches with halt-on-failure, Markdown handoff degrade path |
| Change History | `reference/ai-refinement-history.md` (to-review) | Not a runtime contract: HUB promotion history, closed known gaps, hybrid version notes and changelog |
| Supporting-Context Research | `reference/supporting-context-research.md` (to-review) | Stage 01 step 8 in full: context prompt, work-focus inference, confirm-then-hunt loop, research record |
| Commit Packet | `reference/commit-packet.md` (to-review) | Split-engine handoff at the commit boundary: header, signed-off items under schema names, fallout, decisions left to the user, return slip — prefixed by the shared executor brief from `methodology/engine-handoff-contract.md`; also Stage 06's no-write-path output in either mode |
| Session-Continuation Handoff | `reference/session-continuation-handoff.md` (verified) | Document shape for resuming this flow's own progress in a fresh session when `session_budget_checkpoint` stops the current one: stage reached, items completed, items remaining, recommended priority order |
| Work Item Schemas — Refinable Set | `reference/work-item-schemas.md` (to-review, house extension) | Schema registry for all seven refinable types; story/task/spike/portfolio_epic/bug extensions (bug now carries app_code/root_cause alongside description); sub_task out-of-scope declaration; extension field constraints; mandatory-label, hierarchy-level, and field-capability cross-cutting notes |
| Platform Stakeholder Register | `reference/platform-stakeholder-register.md` (claimed clipping — network-engineering instance) | Stakeholder role-types, coalitions, conflict axes, escalation routing |
| Platform Stakeholder Register — Template | `reference/platform-stakeholder-register-template.md` (verified, house extension) | Domain-neutral register structure for instantiating a stakeholder register in any domain |
| Confluence Instantiation Guide | `reference/confluence-instantiation-guide.md` (verified — 1.2, house extension) | Page-tree structure, mapping rules, and operator checklist for REC-01/02/10 (Confluence migration, Rovo agent deployment) — prepared, not executed |
| On-Engine Validation Checklist | `reference/on-engine-validation-checklist.md` (verified, house extension) | Per-type, per-check matrix for REC-09 (first on-engine validation run) — prepared, not executed |
| Platform Quirks | `reference/platform-quirks.md` (verified, house extension) | Rovo/Copilot-specific execution observations — session state volatility, API parameter-naming differences, tool-inventory churn — evidence behind the `commit_boundary_hardening` house amendment, not the rule itself |
| Provenance spec | `methodology/provenance-spec.md` | Frontmatter rules for all artifacts |
| Governance & Audit | `methodology/governance-and-audit.md` | Gate requirements |
