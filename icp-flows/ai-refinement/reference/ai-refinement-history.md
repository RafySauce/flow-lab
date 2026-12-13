---
id: ai-refinement-history
title: "AI Refinement — Change History"
type: specification
artifact-version: "1.0"
status: living
truth-level: verified
created: 2026-12-12
updated: 2026-12-12
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.1"
data-class: public
related:
  - "[[ai-refinement]]"
  - "[[ai-refinement-hybrid]]"
---

# AI Refinement — Change History

**Not a runtime contract.** Nothing here tells a run what to do. This file
holds the history that used to sit inside `HUB.md` and
`reference/ai-refinement-hybrid.md`, moved here on 2026-12-12 so that
SharePoint-grounded engines find the live contracts whole instead of
history fragments (see
`../decision-log/2026-12-12-sharepoint-ready-restructure.md`). Text is moved
as it was, not rewritten, so paths in the HUB sections are relative to the
flowspace root and paths in the hybrid sections are relative to
`reference/`. When a rule here and a live contract disagree,
the live contract wins; each file's own frontmatter is authoritative for
its truth-level.

## HUB promotion and truth-level history

> Stages 2–6 carry their true review-intensity colors: each stage's skill
> lives in `produced-skills/` (repo top level) — originally promoted
> 2026-07-03, evidence in
> `skill-foundry/decision-log/2026-07-03-ai-refinement-skill-promotion.md`;
> re-gated and re-promoted 2026-08-01 on a confirmed Rovo live test across
> the flow and all six ai-refinement-family skills, evidence in
> `decision-log/2026-08-01-rovo-live-test-reverification.md` and
> `skill-foundry/decision-log/2026-08-01-ai-refinement-skill-batch-reverification.md`.
> Copilot live tests remain outstanding — see Known gaps.
> **2026-10-09:** the operator declared the flow production-ready and
> promoted it, its stage contracts, its reference documents, and all six
> ai-refinement-family skills (plus `bulk-child-creation`) to
> `truth-level: verified`, superseding the 2026-08-05/08-21 `to-review`
> demotions recorded below. Evidence:
> `flow-foundry/decision-log/2026-10-09-production-promotion.md`.
> **2026-10-21:** this HUB and Stages 05–06 return to `to-review` for the
> split-engine commit packet (Sixteenth gap); every other stage and all
> skills keep their 10-09 `verified` status, except `bulk-child-creation`,
> which the same day's citation sweep dropped to `to-review` (1.2; see
> `flow-foundry/decision-log/2026-10-21-source-repo-protocol-rename-and-citation-sweep.md`).
> **2026-10-28:** `bulk-child-creation` 1.2 and the Confluence instantiation
> guide are re-promoted `verified` on operator instruction
> (`flow-foundry/decision-log/2026-10-28-operator-re-promotion.md`).

## HUB known gaps (closed and recorded)

> Per `methodology/governance-and-audit.md` §5a: each entry below is a
> pointer, not an archive — 1–3 sentences plus the decision-log citation
> that carries the full rationale.

Sixteenth gap (2026-10-21): the operator runs Stages 01–05 in a Copilot
Agent Builder agent (static SharePoint copy, read-only Jira/Confluence) and
commits through Rovo, which cannot read the source-repo and holds an older
Confluence copy of this flow (1.21). Closed by the **commit packet**: a new
shared `methodology/engine-handoff-contract.md` (1.0) with a verbatim
executor brief, this flow's `reference/commit-packet.md` (1.0), a Stage 05
split-engine exit (1.8 → 1.9), and a Stage 06 packet entry that also
replaces the bulk-only Markdown handoff document (1.12 → 1.13). Both stages
and this HUB move to `to-review`; no skill content changed. None of this
has run on-engine. Raised by the operator. Rationale:
`decision-log/2026-10-21-split-engine-commit-packet.md`.

Fifteenth gap (2026-08-21): generated `bug` items reached commit without
stating which application was affected or why the defect occurred —
`description`'s 1.3 simplification correctly folded reproduction detail into
one field but left no home for either concern. Closed by adding `app_code`
and `root_cause` as required custom fields on `bug` (work-item-schemas
registry 1.7 → 1.8), with Stage 04 (1.6 → 1.7) eliciting them in dependency
order, Stage 05 (1.7 → 1.8) validating their content rules, Stage 06 (1.11 →
1.12) mapping and post-commit-auditing them, and `field-refinement-cadence`
(1.5 → 1.6) and `jira-commit` (1.11 → 1.12) updated to match — both skills
drop to `to-review`. None of this has run on-engine. Raised by the operator.
Rationale:
`decision-log/2026-08-21-bug-root-cause-and-app-code-fields.md`.

**Gate closure (2026-08-01):** the flow and its six directly-built skills
were re-gated and re-promoted to `truth-level: verified` on a confirmed Rovo
run across the flow, closing the Rovo-path re-gate language on gaps seven
through eleven. Copilot live tests remain outstanding for all six;
`field-refinement-cadence` was never demoted. Evidence:
`decision-log/2026-08-01-rovo-live-test-reverification.md`. **This gate
closure is reopened by the Thirteenth gap below** for `jira-commit` and
`workitem-validation` (content-changed) and the touched stage contracts —
the Rovo path needs a fresh confirmed run before those return to
`verified`; Stages 02–04 and their skills are unaffected and stay at their
2026-08-01 gate status.

Fourteenth gap (2026-08-05): a second operator report on the same
2026-08-04 Rovo session covered two problems the Thirteenth gap below
didn't reach — bulk creation degrading past roughly ten items, and a
request for finer, per-stage context-budget escalation (50%/60%/70%
advisories, a firm stop past 80%) rather than one silent 70% check. Closed
by `bulk-child-creation` 1.0 → 1.1 (sub-batch chunking: sets over ten items
split into sequential sub-batches of ten), a revised
`session_budget_checkpoint` amendment (`reference/ai-refinement-hybrid.md`
1.7 → 1.8) with the escalating-threshold model, a new
`reference/session-continuation-handoff.md` (1.0) spec, and a
context-budget marker added to all six stage `CONTEXT.md` files. A related
repo-wide `export-log` skill build came out of the same conversation but
isn't itself a flowspace artifact. None of this has run on-engine. Raised
by the operator. Rationale:
`decision-log/2026-08-05-bulk-batch-chunking-and-context-budget-awareness.md`.

Thirteenth gap (2026-08-05): an operator retrospective on a live Rovo
session surfaced eight friction points and two resource-consumption
findings — Confluence search returning unreadable-page hits with no
visible degradation, space-name/key confusion, an invalid
Feature-as-child-of-Feature commit attempt, scope/dependency content
landing in the wrong Jira field, guessed API parameters, a state reset
forcing a rebuild, an unconfirmed structural action, and roughly
110,000–140,000 of a 200,000-token window consumed with no surfaced
warning. Closed by three new house amendments in
`reference/ai-refinement-hybrid.md` (1.6 → 1.7): `content_access_verification`
(space-key resolution plus a research-confidence tag),
`commit_boundary_hardening` (API preflight, live hierarchy validation,
field-capability fallback ordering, a post-commit field audit), and
`session_budget_checkpoint` (the ~70%-usage warn-and-offer, superseded by
the Fourteenth gap's escalating model above); a new
`reference/platform-quirks.md` (1.0) records the Rovo-specific evidence
separately from the rule. Stages 01 (1.15 → 1.16), 05 (1.6 → 1.7), and 06
(1.10 → 1.11) carry the changes; `jira-commit` (1.10 → 1.11) and
`workitem-validation` (1.3 → 1.4) — the two skills whose Method actually
changed — move to `truth-level: to-review`. None of this has run on-engine.
Raised via a Rovo session retrospective. Rationale:
`decision-log/2026-08-05-rovo-session-friction-fixes.md`.

Twelfth gap (2026-08-01): `value-decomposition`'s decomposition model
(persona value statements, MVP thinking, vertical-only slicing) doesn't fit
repetitive, procedure-driven work (patch waves, cert rotations,
decommissions, DR drills, migrations). Not closed here — captured as a
skill-primer-brief for a future skill-foundry build grounded in PMI/PMBOK
practice, `skill-foundry/backlog-skill-starters/sp-process-decomposition.md`.
Raised by the operator. Rationale:
`decision-log/2026-08-01-process-decomposition-brief.md`.

Eleventh gap (2026-07-31): the supporting-context research step's search-scope
proposal had no recency signal, as likely to sweep broadly as narrowly.
Closed by revising `supporting_context_research`
(`reference/ai-refinement-hybrid.md` 1.5 → 1.6) to default to the top 3 most
recently touched Confluence spaces/Jira projects plus any the user names, a
conditional OneDrive/SharePoint proposal under Copilot, user-supplied
search-term filters, a 6-month document recency default, and a one-level
child-page/folder relevance pass. Stage 01, `START-HERE.md`, and the two
instantiation/validation reference docs updated to match; none of it has run
on a live engine. Raised by the operator. Rationale:
`decision-log/2026-07-31-supporting-context-research-scope-defaults.md`.

Tenth gap (2026-07-31): the pipeline had no path for a user who already holds
a full item set — forcing N full Band ② runs or hand-creation in Jira.
Closed by **bulk creation mode**: a new `bulk_creation_acknowledgment` house
amendment, a tenth source-input taxonomy row, Band ③, and the
`bulk-child-creation` skill; Stage 01 gains set-shape assessment and the
separate acknowledgment, Stages 02–04 fold into a batch-draft pass (dropping
to `to-review`), Stage 05 validates per item across the batch, and Stage 06
gains batch preview, sequential halt-on-failure commit, and a Markdown
handoff fallback. Load-bearing rule: the pass stops at the edge of the
evidence rather than padding thin rows. None of this has run on-engine.
Raised by the operator. Rationale:
`decision-log/2026-07-31-bulk-creation-mode.md`.

Ninth gap (2026-07-30): `value-decomposition` (built 2026-07-15, fifth gap)
was never wired into this hub's stage table or Stage 01's `CONTEXT.md`,
leaving it orphaned. Closed by adding a decomposition handoff at Stage 01
step 7 (trigger: "decompose," "break down," or equivalent, on a
parent-level type) and listing the skill in the stage table and Layer-3
reference table as a conditional handoff. No skill content changed. None of
this has run on-engine. Raised by the operator. Rationale:
`decision-log/2026-07-30-value-decomposition-wiring-fix.md`.

Eighth gap (2026-07-28): the `mandatory_labels` provenance label changes
from the static `refine-ai-built` to the versioned
`refine-ai-flow-v<version>`, flagging an item as AI-produced and pending
team review — removal signals review completion. Stages 01, 05, and 06,
plus `jira-commit` and `workitem-validation`, updated to match and both
skills updated to match; Stages 05/06 drop to `to-review` (content
change, no re-gate). New coupling: because the label now carries the
flowspace's own version, a future HUB-only version bump still requires
updating `jira-commit`. None of this has run on-engine.
Raised by the operator. Rationale:
`decision-log/2026-07-28-provenance-label-versioning.md`.

Seventh gap (2026-07-27): a chat-session entry point (`START-HERE.md`) now
lets this flow run directly against whatever a chat session has access to,
without an employer-side source-repo. Stage 01 gains degrade branches on
the supporting-context research hunt and the team_code query;
`jira-commit`, `jira-accomplishments-gatherer`,
`confluence-contribution-gatherer`, and `repo-context-enricher` each gain
one named degrade branch, and all move to `truth-level: to-review` pending
a gate re-run. None of it has run on-engine. Rationale:
`decision-log/2026-07-27-chat-session-degrade-paths.md`.

The five skills forming the default per-item pipeline (Stages 2–6) were
promoted `verified` 2026-07-03: evidence in
`skill-foundry/decision-log/2026-07-03-ai-refinement-skill-promotion.md`
and `flow-foundry/decision-log/2026-07-03-ai-refinement-promotion.md`.
Remaining gap: no skill is deployed to a live engine yet — first
on-engine invocation per skill happens at deployment, the operator's act,
recorded in each skill card.

| Skill | Primer brief | Target stage | Status |
|---|---|---|---|
| `context-elicitation` | `sp-context-elicitation` | 2 | verified — 1.5 (nine-type input taxonomy, supporting-context steering: architecture material seeds the stakeholder sweep, prior completed items seed "tried before"); re-gated and promoted 2026-08-01 on a confirmed Rovo live test; Copilot live test still outstanding |
| `scope-dependency-mapper` | `sp-scope-dependency-mapper` | 3 | verified — 1.3 (SAD/topology integration-seam dependency sweep, prior-process risk seeding); re-gated and promoted 2026-08-01 on a confirmed Rovo live test; Copilot live test still outstanding |
| `field-refinement-cadence` | `sp-field-refinement-cadence` | 4 | verified — 1.6 (bug field ordering and conflict checks extended for app_code/root_cause); content change 2026-08-21; promoted 2026-10-09 on operator instruction (previously re-gated and promoted 2026-08-01 on a confirmed Rovo live test) |
| `workitem-validation` | `sp-workitem-validation` | 5 | verified — 1.4 (completeness scan names any excerpt-only/inaccessible research grounding backing a required field); content change 2026-08-05; promoted 2026-10-09 on operator instruction (previously re-gated and promoted 2026-08-01 on a confirmed Rovo live test) |
| `jira-commit` | `sp-jira-commit` | 6 | verified — 1.12 (API preflight, hierarchy-level validation before parent-link writes, field-capability testing, post-commit field audit, bug app_code/root_cause custom-field discovery); content change 2026-08-21; promoted 2026-10-09 on operator instruction (previously re-gated and promoted 2026-08-01 on a confirmed Rovo live test) |
| `value-decomposition` | `sp-value-decomposition` | 1 (conditional handoff, not the stage's default path) | verified — 1.1 (built 2026-07-15; wired into Stage 01's CONTEXT.md 1.13 and this table 2026-07-30, wording covering "break down" phrasing added same day — see Ninth gap; 1.1 added the bulk-creation branch for a large accepted child set; re-gated and promoted 2026-08-01 on a confirmed Rovo live test); Copilot live test still outstanding |
| `bulk-child-creation` | `sp-bulk-child-creation` | 1 (conditional handoff into Band ③, replacing Band ② for that set) | verified — 1.2 (built 2026-07-31, gated and promoted 2026-08-01 on a confirmed Rovo live test; 1.1 added ≤10-item sub-batch chunking 2026-08-05, promoted 2026-10-09 on operator instruction; 1.2 citation sweep 2026-10-21 dropped it to `to-review`; re-promoted 2026-10-28 on operator instruction (`flow-foundry/decision-log/2026-10-28-operator-re-promotion.md`)); Copilot live test still outstanding |

Second gap (2026-07-03): the work-item schema registry originally covered
only `solution_epic`/`feature`; `story`/`task`/`spike` schemas are
house-drafted at `to-review`, pending operator ratification against the
real Jira project configuration at instantiation. The two proposed spike
fields were applied to `jira-commit` ahead of ratification. Rationale:
`decision-log/2026-07-03-work-item-schema-extension.md`; revision evidence:
`skill-foundry/decision-log/2026-07-03-ai-refinement-skill-revision-pass.md`.

Third gap (2026-07-03): the first on-engine invocation (Rovo)
surfaced five defects at the commit boundary — raw Markdown reaching Jira
fields, silent parent assignment, a fabricated due date, no
status-transition offer, and missing board-required fields on
`story`/`spike`. All five fixed in `jira-commit` 1.2 → 1.3,
`field-refinement-cadence` 1.1 → 1.2, and the schema registry 1.0 → 1.1.
Rationale: `decision-log/2026-07-03-stage06-feedback-revision.md`; gate
evidence:
`skill-foundry/decision-log/2026-07-03-stage06-feedback-revision-pass.md`.

Gap update (2026-07-03, drift-analysis revision pass): the same five house
amendments backported into `reference/ai-refinement-hybrid.md`, plus
communication_style enforcement, a broadened source-input taxonomy, a
domain-configurable stakeholder register, and fast-track mode — new
spec-only capabilities across Stages 01–06 and four produced skills, none
run on-engine. Two prep artifacts (`reference/confluence-instantiation-guide.md`,
`reference/on-engine-validation-checklist.md`) scope deployment and
validation, prepared but not executed. Rationale:
`decision-log/2026-07-03-fast-track-mode.md`,
`decision-log/2026-07-03-communication-style-enforcement.md`,
`decision-log/2026-07-03-source-input-taxonomy-expansion.md`,
`decision-log/2026-07-03-stakeholder-register-domain-split.md`,
`decision-log/2026-07-03-hybrid-clipping-house-amendments.md`,
`decision-log/2026-07-03-deployment-artifacts-prepared.md`; gate evidence:
`skill-foundry/decision-log/2026-07-03-communication-style-and-fast-track-skill-revision-pass.md`.

Fourth gap (2026-07-07): the refinable set grew by two types —
`portfolio_epic` (new top of the hierarchy) and `bug` (new peer of
`story`/`task`/`spike`) — added at `truth-level: to-review` in the schema
registry, with Stages 01/02/03/06 and four skills updated to route them;
none of it has run on-engine or been re-gated. Same-day feedback simplified
`bug`'s fields to a single `description` field and confirmed
`portfolio_epic`'s field set unchanged. Rationale:
`decision-log/2026-07-07-portfolio-epic-and-bug-type-extension.md` and
`decision-log/2026-07-07-bug-field-simplification-and-portfolio-epic-confirmation.md`.

Fifth gap (2026-07-15): a sixth house amendment, `mandatory_labels`, adds
`refine-ai-built` and a `<team_code>-<yyyy>-q<n>` planning label (exempt for
the two epic types); Stages 01/05/06 resolve, gate, and apply them, with
`jira-commit` and `workitem-validation` updated and dropped to `to-review`.
Raised by the operator. Also records a value-delivery decomposition
capability designed but not built, handed off as
`skill-foundry/completed-skill-starters/sp-value-decomposition.md`. Rationale:
`decision-log/2026-07-15-provenance-and-planning-labels.md`.

Sixth gap (2026-07-21): a seventh house amendment,
`supporting_context_research`, makes intake active — prompting for held
context, inferring work focus, and proposing a confirmed-before-search
Confluence/Jira research scope. The source-input taxonomy gains a ninth
row; Stage 01 gains the research step; Stages 02/03 and the
`context-elicitation`/`scope-dependency-mapper` skills move to `to-review`.
Raised by the operator; none of it has run on-engine. Rationale:
`decision-log/2026-07-21-supporting-context-research.md`; gate evidence:
`skill-foundry/decision-log/2026-07-21-supporting-context-skill-revision-pass.md`.

## Hybrid definition: ingest-note version history (1.2 to 1.8)

> **1.2**
> adds a sixth amendment, `mandatory_labels` — unlike the first five, it
> wasn't discovered through on-engine defect feedback but raised directly by
> the operator (provenance + planning-quarter traceability); see
> `decision-log/2026-07-15-provenance-and-planning-labels.md`. **1.3** adds a
> seventh, `supporting_context_research` — also operator-raised: the pipeline
> now actively looks for grounding documents (SAD and other relevant
> documentation, profiled by work focus) instead of only classifying what the
> user pastes in; see
> `decision-log/2026-07-21-supporting-context-research.md`. **1.4** revises
> `mandatory_labels`: the provenance label is no longer the static
> `refine-ai-built` — it is now `refine-ai-flow-v<version>`, carrying the
> flowspace's own `artifact-version`, and the amendment now states the
> label's purpose in the rule itself (a pending-review flag the team removes
> once their review is complete) rather than leaving it implicit; see
> `decision-log/2026-07-28-provenance-label-versioning.md`. **1.5** adds an
> eighth, `bulk_creation_acknowledgment` — also operator-raised: the pipeline
> now recognizes set-shaped input and offers a bulk creation mode behind a
> separate, explicit acknowledgment, with anti-fabrication and
> suggested-work-separation fixed in the rule; see
> `decision-log/2026-07-31-bulk-creation-mode.md`. `truth-level`
> returns to `to-review`: the new amendment is house-authored pending
> operator sign-off. **1.6** revises the seventh amendment,
> `supporting_context_research`, in place — no new amendment number: the
> agent's default *proposed* scope now comes from recency (the requesting
> user's most recently created/touched Confluence spaces and Jira projects,
> expanded to any spaces/projects tied to people or teams the user names or
> that appear in supplied material) rather than pure inference; a new
> engine-conditioned OneDrive/SharePoint surface is proposed when the host
> engine is Copilot and a live Microsoft Graph/OneDrive connector is
> present; the user may supply search-term filters (technology stack names,
> app/system codes, team names, team member names) as an addition to or
> explicit override of agent-proposed terms; a default 6-month time-frame
> now bounds document recency unless the user states otherwise; and a parent
> Confluence page or OneDrive folder entering the session gets a quick
> one-level relevance pass over its children rather than being treated as
> self-contained. Confirm-then-hunt discipline is unchanged throughout —
> these are defaults for the proposal, never an unconfirmed auto-search; see
> `decision-log/2026-07-31-supporting-context-research-scope-defaults.md`.
> **1.7** adds three amendments (ninth through eleventh), all drawn from a
> 2026-08-04 Rovo session retrospective: `content_access_verification`
> (Confluence space-key resolution plus a research_confidence tag —
> verified/excerpt-only/inaccessible — on every document the research step
> touches, since CQL/metadata access and full-body read access are different
> permission gates the pipeline previously treated as one);
> `commit_boundary_hardening` (four disciplines at the Stage 06 commit
> boundary: reading write-API stubs before the first call, validating
> hierarchy levels against a live project query before setting a parent
> link, testing each custom field's actual accepted format instead of
> defaulting to the description fallback, and re-reading the created issue
> after commit to confirm every required field actually landed); and
> `session_budget_checkpoint` (an advisory warn-and-offer when estimated
> context consumption crosses roughly 70% of the platform's window, with a
> summarized handoff document as the alternative to continuing). All three
> are operator-raised via the retrospective, not discovered through this
> repo's own on-engine testing; see
> `../decision-log/2026-08-05-rovo-session-friction-fixes.md`. `truth-level`
> returns to `to-review`. **1.8** revises the eleventh amendment,
> `session_budget_checkpoint`, in place — no new amendment number: a second,
> independent operator report of the same underlying incident asked for the
> single 70% trigger to become three escalating thresholds (50/60/70%,
> informational through quality-degradation advisory) plus a firmer
> stop-and-split response past 80%, and for every stage boundary to
> self-report its own context-remaining estimate on a schedule rather than
> only checking silently in the background. The handoff document's shape
> also moved out of the amendment's own prose into a dedicated reference
> artifact, `reference/session-continuation-handoff.md`, matching the
> existing cross-flow handoff-contract's pattern; and `bulk-child-creation`
> gains a related but independent fix — sequential creation now splits a set
> over ten items into sub-batches of at most ten — since the same
> retrospective's bulk-creation pass also lost track mid-batch. See
> `../decision-log/2026-08-05-bulk-batch-chunking-and-context-budget-awareness.md`.

## Hybrid definition: changelog

## Changelog

- **1.8** (2026-08-05) — Revised the eleventh house amendment,
  `session_budget_checkpoint`, in place (no new amendment number): the single
  70%-usage trigger became three escalating thresholds (50% informational,
  60%/70% quality-degradation advisory, past 80% a stop-and-propose-a-split
  response), the agent now self-reports at every stage boundary and after
  every bulk-creation sub-batch ("Stage <n> — context remaining:
  ~<percent>%") rather than only checking silently in the background, and
  the handoff document's shape moved into a dedicated reference artifact,
  `reference/session-continuation-handoff.md`, modeled on the existing
  cross-flow handoff-contract pattern. Remains advisory and informational
  only — narrows no other amendment, adds no creation or commit gate.
  Companion fix in the same pass, unrelated to this amendment:
  `bulk-child-creation` (1.0 → 1.1) now splits a set over ten items into
  sequential sub-batches of at most ten, since the same retrospective's
  bulk-creation pass also lost track mid-batch. Raised by a second,
  independent operator report of the same 2026-08-04 incident. See
  `decision-log/2026-08-05-bulk-batch-chunking-and-context-budget-awareness.md`.
- **1.7** (2026-08-05) — Added three house amendments (ninth through
  eleventh), all drawn from an operator retrospective on a live Rovo session
  rather than discovered through this repo's own on-engine testing:
  `content_access_verification` (Confluence space-key resolution before
  content queries, plus a `research_confidence` tag —
  verified/excerpt-only/inaccessible — on every document the supporting-context
  research step touches, since CQL/metadata access and full-body read access
  turned out to be different permission gates the pipeline had been treating
  as one); `commit_boundary_hardening` (api_preflight — read write-API stubs
  before the first call; hierarchy validation against a live project query
  before setting a parent link, with structurally valid alternatives offered
  on mismatch instead of a raw API error; field-capability testing — ADF,
  then plain text, then description-with-gap-named, tested per field instead
  of defaulting to description; and a post-commit field audit that re-reads
  the created issue and reports any schema-required field that didn't
  actually land); and `session_budget_checkpoint` (an advisory warn-and-offer
  at roughly 70% of the platform's context window, with a summarized handoff
  document as the alternative to continuing). Raised via the retrospective,
  not discovered on-engine. `truth-level` returns to `to-review`. See
  `../decision-log/2026-08-05-rovo-session-friction-fixes.md`.
- **1.6** (2026-07-31) — Revised the seventh house amendment,
  `supporting_context_research`, in place: the agent's default proposed
  scope now comes from recency (top 3 most recently created/touched
  Confluence spaces and Jira projects for the requesting user, expanded to
  spaces/projects tied to any person or team the user names or that appears
  in supplied material) instead of pure inference; a new engine-conditioned
  OneDrive/SharePoint surface is proposed when the host engine is Copilot
  and a live Microsoft Graph/OneDrive connector is present, folded into the
  same scope confirmation, and skipped with a recorded gap otherwise; the
  user may supply search-term filters (technology stack names, app/system
  codes, team names, team member names) as an addition to or explicit
  override of agent-proposed terms; documents are bounded by a default
  6-month recency window unless the user states otherwise; and a parent
  Confluence page or OneDrive folder entering the session gets a quick
  one-level relevance pass over its children rather than being treated as
  self-contained. Confirm-then-hunt discipline is unchanged — these are
  defaults for the proposal only, never an unconfirmed auto-search.
  Raised directly by the operator. `truth-level` stays `to-review`. See
  `decision-log/2026-07-31-supporting-context-research-scope-defaults.md`.
- **1.5** (2026-07-31) — Added an eighth house amendment,
  `bulk_creation_acknowledgment`: the pipeline recognizes set-shaped input
  (spreadsheet, export, pasted list, vendor documentation, conversation, or an
  accepted decomposition child set) and proposes bulk creation mode — a
  separate axis from fast-track, composing with it rather than widening it.
  The mode requires an acknowledgment taken as its own act, distinct from both
  the responsibility notice and the mode selection, stating the count, the
  single-approval-creates-all consequence, the AI-drafted accuracy caveat, the
  team-review requirement, and the absence of rollback; the caution is
  restated at the pre-creation review with the final count. Two load-bearing
  behaviors are fixed in the rule: anti-fabrication (stop at the edge of the
  evidence and name underspecified items rather than padding them) and
  separation of suggested work (opt-in, labelled separately, warned). Bulk
  compresses cadence only — schemas, acceptance criteria, formatting, and both
  mandatory labels are unchanged per item. Raised directly by the operator,
  not discovered on-engine. The `mandatory_labels` illustrative version was
  also refreshed to `refine-ai-flow-v1.18` — the example had drifted while the
  flowspace advanced, though the rule itself (the label carries the
  flowspace's own `artifact-version`) was always correct. See
  `decision-log/2026-07-31-bulk-creation-mode.md`.
- **1.4** (2026-07-28) — `mandatory_labels` revised: the provenance label
  changes from the static `refine-ai-built` to `refine-ai-flow-v<version>`
  (this flowspace's own `artifact-version`, e.g. `refine-ai-flow-v1.14`),
  replacing it outright rather than adding a second label. No live query
  needed — the version is known at session start. The rule now states the
  label's purpose explicitly: it flags an item as AI-produced and pending
  team review, and is removed by the team once their review is complete.
  Raised directly by the operator. See
  `decision-log/2026-07-28-provenance-label-versioning.md`.
- **1.3** (2026-07-21) — Added a seventh house amendment,
  `supporting_context_research`: a Stage 01 research step that prompts the
  user for held context (Confluence, Miro exports, PDFs, email), infers the
  work focus (engineering/enhancement → SAD-first architecture/data/topology
  set; operations → runbooks/MOPs and prior completed same-type processes in
  the same areas), proposes a user-confirmed read-only research scope across
  Confluence and Jira, and hunts iteratively with every widening explicitly
  user-confirmed. Raised directly by the operator, not discovered on-engine.
  `truth-level` returns to `to-review` pending operator sign-off of the new
  amendment. See `decision-log/2026-07-21-supporting-context-research.md`.
- **1.2** (2026-07-15) — Added a sixth house amendment, `mandatory_labels`:
  `refine-ai-built` provenance on every committed item plus a
  `<team_code>-<yyyy>-q<n>` planning label on `feature`/`story`/`task`/
  `spike`/`bug` (portfolio_epic/solution_epic exempt from the gate).
  team_code is resolved via a live Stage 01 query of the target project/space
  rather than fixed config; the quarter is elicited once per session with a
  Stage 06 per-item override; Stage 05 enforces both as a warn-and-bypass
  gate, not a hard halt. Raised directly by the operator, not discovered
  on-engine. See `decision-log/2026-07-15-provenance-and-planning-labels.md`.
- **1.1** (2026-07-03) — Added the House Amendments section: five rules
  proven necessary by on-engine operation and a drift analysis, appended
  below the unchanged source material rather than merged into it. Bumped
  `truth-level` from `claimed` to `to-review` to reflect the file's mixed
  provenance (unreviewed source + house amendments pending sign-off). See
  `decision-log/2026-07-03-hybrid-clipping-house-amendments.md`.
- **1.0** (2026-07-03) — Initial ingest, captured as-is per the clipping
  convention (responsibility-notice policy link redacted for the public
  mirror).

## Work item schemas: version notes (moved here 2026-12-12)

The opening note and cross-cutting sections of `work-item-schemas.md` as they stood at 1.11, moved here when that file was cut to its runtime content. Text unchanged.

The single schema registry Stage 01 loads from, and since 1.10 the only
schema authority for every type. The retired hybrid clipping used to define
`solution_epic` and `feature` and win on divergence; that split ended when the
clipping was retired (`../decision-log/2026-12-12-retire-hybrid-clipping.md`),
and `feature.children` here (which includes `bug`) is now simply correct
rather than a documented divergence. The `story`, `task`, and
`spike` schemas below are house extensions at `truth-level: to-review`:
operator ratification, and confirmation against the real Jira project
configuration at instantiation, are still owed (see the decision log,
`../decision-log/2026-07-03-work-item-schema-extension.md`). **1.1** adds
`type_of_work`/`work_category` to `story` and `spike` (they were already on
`feature` and `task`) per an operator-observed defect on the first on-engine
run — see `../decision-log/2026-07-03-stage06-feedback-revision.md`; this
lands in the same to-review bundle awaiting ratification, not a separate
approval. **1.2** brings `portfolio_epic` into the refinable set (top of the
hierarchy, parent of `solution_epic`) and adds `bug` as a house-authored peer
of `story`/`task`/`spike` under `feature` — both are house extensions at
`truth-level: to-review`, same as `story`/`task`/`spike` before them; see
`../decision-log/2026-07-07-portfolio-epic-and-bug-type-extension.md`. **1.3** (operator feedback) simplifies `bug` from
four bug-specific custom fields down to a single standard `description`
field (steps to reproduce, expected result, actual result, severity, and
environment now fold into that one field's content instead of living as
separate custom fields) and confirms `portfolio_epic`'s field set is
unchanged — the operator affirmed it should carry every field `solution_epic`
carries, which 1.2 already implemented; see
`../decision-log/2026-07-07-bug-field-simplification-and-portfolio-epic-confirmation.md`.
**1.4** adds a cross-cutting note (see "Mandatory labels," below) that every
committed item carries the two labels defined by the `mandatory_labels` house
amendment in `ai-refinement-rules.md` — no `fields:` changes for any type,
since labels aren't schema fields; see
`../decision-log/2026-07-15-provenance-and-planning-labels.md`. **1.5**
updates that note: the provenance label is now `refine-ai-flow-v<version>`
(this flowspace's own `artifact-version`), replacing the static
`refine-ai-built`, and states the label's purpose (pending-review flag,
removed by the team once review is complete); see
`../decision-log/2026-07-28-provenance-label-versioning.md`. **1.6** adds a
second cross-cutting note (see "Bulk creation mode," below) recording that
bulk creation mode changes cadence only — every schema here applies per item
unchanged, and a row whose context cannot support a required field is reported
underspecified rather than padded to satisfy it; no `fields:` changes for any
type; see `../decision-log/2026-07-31-bulk-creation-mode.md`. **1.7** adds a
third cross-cutting note ("Hierarchy levels and field capability," below)
clarifying that this registry's `children:` relationships encode design
intent, not a live project's actual configured hierarchy or field metadata —
both are now confirmed at Stage 06 commit time per the
`commit_boundary_hardening` house amendment; no `fields:` changes for any
type; see `../decision-log/2026-08-05-rovo-session-friction-fixes.md`. **1.8**
adds `app_code` and `root_cause` to `bug` as required custom fields (operator
instruction: every bug the ai-refinement flow generates must state which
application it affects and why the defect occurs, not only what was
observed) — `bug` moves from three required fields to five; see
`../decision-log/2026-08-21-bug-root-cause-and-app-code-fields.md`.

### Mandatory labels (cross-cutting; house extension, 2026-07-15; revised 2026-07-28)

Every item this pipeline commits carries the two labels defined by the
`mandatory_labels` house amendment in `ai-refinement-rules.md`:
`refine-ai-flow-v<version>` (the concrete value WR-01 states in `../HUB.md`,
which is the HUB's own `artifact-version` — all seven refinable types, every mode; replaces the
earlier static `refine-ai-built`, not added alongside it) and, for `feature`,
`story`, `task`, `spike`, `bug` only, a `<team_code>-<yyyy>-q<n>` planning
label (`portfolio_epic`/`solution_epic` sit at a multi-year/multi-quarter
outcome horizon and are exempt from the second label's gate). The provenance
label's purpose: it flags an item as AI-produced and pending team review; the
team removes it once their review of the item is complete. These are Jira
labels, not schema fields, so no `fields:` entry changes below — Stage 01
states the provenance label (no query needed, unlike team_code) and resolves
the planning label's two components, Stage 05 runs a distinct mandatory-label
check (a warn-and-bypass gate, not a hard halt), and Stage 06 applies them at
commit. See `../decision-log/2026-07-28-provenance-label-versioning.md` (and
`../decision-log/2026-07-15-provenance-and-planning-labels.md` for the
labels' original introduction).

### Bulk creation mode (cross-cutting; house extension, 2026-07-31)

Nothing in this registry changes for bulk creation mode
(`bulk_creation_acknowledgment` in `ai-refinement-rules.md`), and that is the
point worth stating rather than leaving to inference: **bulk compresses
cadence, not standards.** Every schema below applies per item exactly as it
does in a single-item run — the same required-field set for the type, the same
extension field constraints, the same mandatory labels, the same formatting
rules. Acceptance criteria in particular stays a hard gate for every item in a
batch; nothing about an item arriving in a set of forty relaxes it.

What differs is only how the fields get filled and confirmed: drafted from the
provided context and confirmed per item at one batch review, rather than
elicited and confirmed per field. Where a row's context does not support a
required field, the item is reported **underspecified with that field named**
and falls out of the batch — it is never padded to satisfy the schema, because
a fabricated field passes this registry's checks exactly as well as a real one.
A mixed-type set is permitted (a feature's children may legitimately include
stories, tasks, and a spike); each row loads its own type's schema from below.
See `../decision-log/2026-07-31-bulk-creation-mode.md`.

### Maturity paths (cross-cutting; house extension, 2026-12-12)

The required-field lists below hold on every path that commits. What changes
by path is the state each field may be in, not which fields are required.
On the Scaffold path every required field is present, but some may be
provisional or hold open questions, written as questions. The canonical
rules, including which fields may hold what, are in `maturity-paths.md`
("Field completeness"). A committed scaffold also carries the
`refine-scaffolded-item` label (WR-11), a Jira label, not a schema field.

### Hierarchy levels and field capability (cross-cutting; house extension, 2026-08-05)

This registry's `children:` relationships below encode this pipeline's
*design intent* for the hierarchy — Portfolio Epic → Solution Epic → Feature
→ (Story | Task | Spike | Bug) → Sub-Task. They are not a substitute for the
target Jira project's own configured issue-type hierarchy, which can diverge
from this design (a different project's board may not carry every level, or
may number them differently). Stage 06 confirms the actual live hierarchy
level of both the proposed parent and the item being committed before
setting any parent link — `parent.hierarchyLevel == child.hierarchyLevel +
1` — rather than relying on this registry's `children:` list alone; a
mismatch halts the commit and offers structurally valid alternatives instead
of reaching the API as a failed write. See the `commit_boundary_hardening`
house amendment in `ai-refinement-rules.md` and Stage 06's Process for the
full validation and recovery flow.

The same commit-time discipline applies to custom-field mapping: this
registry names the required fields per type, but a project's actual field
metadata (e.g. a field typed `string` rather than `doc`) does not by itself
determine what content that field will accept. Stage 06 tests each custom
field's real capability (ADF, then plain text, then a description fallback
with the gap named) rather than assuming the safest-looking option — the
registry stays the source of *which* fields are required; it does not claim
to know how each will actually accept content on a given instance. See
`../decision-log/2026-08-05-rovo-session-friction-fixes.md`.
