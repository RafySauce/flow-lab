---
id: export-and-field-requirements
title: "Export & Field Requirements — Live/Export Parity Contract"
type: specification
artifact-version: "1.3"
status: living
truth-level: verified
created: 2026-07-28
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: flow-foundry
generated-by-version: "1.5"
data-class: public
related:
  - "[[portfolio-rationalization]]"
  - "[[close-score-model]]"
  - "[[work-item-schemas]]"
---

# Export & Field Requirements — Live/Export Parity Contract

What Stage 01 needs from a source, how live Jira and an export produce the same
normalized shape, and what happens when a field is missing.

---

## 1. The parity contract

**Stages 02–06 never know which source a cycle used.** Stage 01 emits one
canonical item set and one field-availability report, and everything downstream
reads only those. This is the whole reason the flow can take either input.

Two consequences worth stating plainly:

- A field that live Jira exposes but the export omits (or vice versa) is a
  **parity defect**, not a source difference to work around downstream. Fix it
  at Stage 01 or record it as unavailable for the whole cycle.
- Scores from a live-bound cycle and an export-bound cycle over the same
  portfolio must match. If they do not, the normalization is wrong. This is a
  checkable property and worth checking once at instantiation.

## 2. Required field set

The fields the flow's signals are built on. Jira field names vary by
configuration — the left column is this flow's canonical name, and the instance
maps its real fields onto it at Stage 01.

| Canonical field | Used by | Required |
|---|---|---|
| Issue key | All stages — item identity | **Yes** — no key, no run |
| Summary | Stage 03 (mapping), Stage 05 (packet), Stage 02 (hierarchy view node labels) | **Yes** |
| Status | Stage 02 (counts), Stage 04 (§3.5 adjustment) | **Yes** |
| Status Category | Stage 04 — fallback when a status is unmapped | Strongly preferred |
| Assignee | Stage 02 (workload), Stage 05 (outreach routing) | Strongly preferred |
| Created | Stage 02 (age ranking), Stage 04 (age dimension) | **Yes** |
| Updated | Stage 02, Stage 04 (staleness dimension) | **Yes** |
| Issue Type | Stage 01 (connected-space discovery), Stage 02 (hierarchy level, orphan classification by type) | Strongly preferred |
| Due date | Stage 02 (due-date categories), Stage 04 (overdue) | Preferred |
| Priority | Stage 02 (distribution) | Optional |
| Description | Stage 03 (mapping) | Preferred |
| Business Outcome | Stage 03 — highest-value mapping field | Preferred |
| Scope | Stage 03 | Optional |
| Acceptance Criteria | Stage 03 | Optional |
| Dependencies | Stage 03 (secondary matches) | Optional |
| Risks | Stage 03 (weakest mapping signal) | Optional |
| Parent key | Stage 01 (connected-space discovery), Stage 02 (hierarchy view, orphan/dangling-reference detection), Stage 05 (merge-candidate context) | Strongly preferred |
| Comments | Stage 04 — human-touch staleness refinement | Optional |
| Labels | Stage 02 (lens) | Optional |

**Hard requirements** — the flow cannot run without Issue key, Summary, Status,
Created, and Updated. Stage 01 halts if any is absent.

Field names, types, and the hierarchy these map onto are in
`icp-flows/ai-refinement/reference/work-item-schemas.md`. This flow **reads**
that registry; it never writes to the fields it describes.

## 3. Degraded-signal handling

A missing optional field degrades the flow; it does not stop it. Stage 01
records every absence in the field-availability report, and the affected stage
states the degradation in its output rather than silently scoring around it.

| Missing | Effect | Handling |
|---|---|---|
| Business Outcome | Weaker objective mapping — the highest-value mapping field is gone | Mapping proceeds on remaining fields; every mapping in the cycle is flagged reduced-confidence |
| Description | Substantially weaker mapping | As above; a Summary-only mapping is explicitly flagged in Stage 03's output |
| Due date | No overdue component | Overdue contributes 0. **Not** treated as "not overdue" in reporting — reported as unknown |
| Assignee | No workload lens, no outreach routing | Stage 02 reports the unassigned count; Stage 05 routes those packets to the operator |
| Comments | Staleness uses raw `Updated` | Staleness scores flagged low-confidence per `close-score-model.md` §3.3 |
| Status Category | Unmapped statuses cannot fall back | Unmapped statuses score 0 and are flagged individually |
| Issue Type | No hierarchy level to place a node at, and no way to tell an ART-board connected space from a same-level reference | Stage 01's connected-space discovery and Stage 02's hierarchy view are explicitly marked unavailable, naming the missing field; every other section of both stages runs unaffected |
| Parent key | No parent-chain to trace | Stage 01's connected-space discovery has nothing to find (stated plainly, not treated as "no connected spaces exist"); Stage 02's hierarchy view is unavailable; Stage 05's merge-candidate context loses that input |

**The rule underneath all of these:** a missing signal scores zero, never a
penalty. Absent data is not evidence of neglect — an item is not more closeable
because its export lacked a column.

## 4. Field-completion denominator

Stage 02 computes populated-fields-over-available-columns per item. The
denominator rule:

1. **The denominator is the count of §2's canonical field set that resolve for
   this cycle's field map — not the raw column count of the source.** Stage 01
   maps each of §2's canonical fields (Issue key through Labels — 19 fields) to
   a real column in whatever it is bound to; the denominator is how many of
   those 19 resolve, not how many columns the source happens to carry. A raw
   export routinely carries far more columns than that — unused custom fields,
   workflow scaffolding, integration metadata the flow never reads — none of
   which belong in a completion denominator for tickets this flow scores.
2. **This is what makes the figure comparable across cycles *and* across Jira
   configurations.** A raw column count made a 216-column portfolio and a
   90-column portfolio produce percentages that looked comparable and were
   not — the two configurations disagreed on what a column even was. Pegging
   the denominator to this flow's own fixed canonical set removes that
   disagreement: both cycles denominate against the same ≤19 fields, so a
   completion shift is either a real change in how thoroughly tickets are
   filled out or a change in which canonical fields this instance's Jira
   configuration exposes at all — and the second case is visible, not hidden,
   because it moves the denominator itself. Resolved 2026-08-01, closing the
   open question the intake brief carried; rationale in
   `flow-foundry/decision-log/2026-08-01-portfolio-rationalization-gap-ratifications.md`.
3. **Record the resolved denominator per cycle** — the count and which (if any)
   of the 19 canonical fields were unavailable this cycle — in the cycle's
   decision log alongside the item count, so a cycle-over-cycle comparison can
   tell whether a completion shift is real or an artifact of a changed
   canonical-field set.
4. **Count a field populated** when it holds a non-empty, non-whitespace value.
   Jira's placeholder empties (`None`, `-`, an empty rich-text container that
   serializes as markup with no text) count as empty.
5. **Same denominator for every item in a cycle.** Per-item denominators would
   make completion percentages incomparable within the cycle, which is the one
   comparison Stage 02 actually needs.

Absolute counts travel with every percentage (`44 of 19 — 23.2%`), because the
denominator matters and a bare percentage hides it.

## 5. Source binding — live Jira

- **Scope:** one project or space per cycle, named by the operator at Stage 01.
  A JQL filter may narrow it; the filter is recorded verbatim in the cycle log,
  because a scope change between cycles invalidates comparison.
- **Access:** read-only, via the engine's native Jira capability — the same
  access class `ai-refinement` Stage 01 uses for its label query. No write
  scope is needed or requested at any point in this flow.
- **Pagination:** portfolios exceed page limits. Stage 01 confirms the returned
  item count matches the query's reported total before proceeding; a silent
  truncation would corrupt every distribution in Stage 02.

## 6. Source binding — export

- **Formats:** CSV or XLSX, as Jira's issue-navigator export produces them.
- **Header row:** the column set is the denominator source (§4) and the field
  map's left-hand side. Capture it before parsing rows.
- **Multi-value columns:** Jira exports repeated fields (labels, comments,
  links) as repeated columns with identical headers. Collapse repeats into one
  canonical field before normalization, and count the collapsed field once in
  the denominator — not once per repeat, which would inflate the denominator
  for portfolios with many comments.
- **Embedded newlines and delimiters** in description and comment fields are
  routine in Jira exports. Parse with a real CSV reader honoring quoting; a
  naive line-split produces phantom rows and a corrupted item count.
- **Item-count confirmation:** the operator states the expected item count at
  Stage 01 and it is checked against the parsed count. A mismatch halts.

## 7. Data-class screening at intake

Exports are the higher-risk carrier, and Stage 01's screen is calibrated for
them. A raw export pulls every column — comments and custom fields routinely
carry personal names, customer references, hostnames, and occasionally
credentials pasted into a ticket by someone in a hurry.

- The screen runs **before the data is typed further** — before profiling,
  before mapping.
- Content above the instance's sanctioned ceiling (set by the operator's classification binding) halts
  the run. It is not redacted and carried forward: redaction at this volume is
  not reliably verifiable.
- Assignee names are expected and permitted at the ceiling. They are the flow's
  only sustained personal-data surface, and the reason Stage 02 outputs a
  distribution rather than a named ranking.
- **Nothing from a real portfolio ever enters this public repo** — instance
  data lives in employer tenancy, per `methodology/source-repo-protocol.md`.

## 8. Hierarchy linkage and connected-space discovery

Stage 01's connected-space discovery step and Stage 02's hierarchy view (both
added 2026-08-01) read `Issue Type` and `Parent key` together. This section
states what those two canonical fields mean here and how they relate to the
hierarchy `icp-flows/ai-refinement/reference/work-item-schemas.md` defines.

- **`Parent key` is one canonical name for whichever hierarchy-linking field
  the instance actually uses at a given level.** Jira configurations vary:
  the same portfolio may use a classic "Epic Link" field for one hierarchy
  step and a "Parent"/"Parent Link" field for another, per
  `ai-refinement`'s `parent_mapping_confirmation` house amendment
  (`icp-flows/ai-refinement/06-jira-commit-and-close/CONTEXT.md`). Stage 01's
  field-mapping step (§2, above) resolves whichever field the instance
  populates at each level onto this one canonical name — this flow **reads**
  those links; it never sets one.
- **`Issue Type` is what places an item at a hierarchy level** (Portfolio
  Epic / Solution Epic / Feature / Story / Task / Spike / Bug — the
  refinable set `work-item-schemas.md` defines) and is what lets Stage 01
  tell "a reference to a same-level item" apart from "a reference to a
  genuinely connected space." Neither field is a **hard** requirement — the
  flow's baseline distributions, scoring, and packets run without them — but
  both are **strongly preferred**, because without them the hierarchy view
  and connected-space discovery cannot run at all rather than merely running
  in a degraded form.
- **The ART-board pattern this exists for:** one overarching board — often
  an Agile Release Train (ART) board — holds the portfolio and solution
  epics that drive strategic goals across several feature-delivery team
  projects, each with its own board. A cycle scoped to one team project's
  backlog therefore routinely finds `Parent key` values pointing at issue
  keys outside that project. Stage 01 surfaces those as candidate connected
  spaces rather than silently reporting every referencing item as an orphan.
- **An orphan and a dangling reference are different findings, reported
  separately** (Stage 02, step 9): an orphan is a `Parent key` never
  populated at all; a dangling reference is a `Parent key` populated but
  unresolved within this cycle's scope (declined connected-space discovery,
  a resolution that failed, or a genuinely broken link). Collapsing the two
  into one count would hide which situation is which, and they call for
  different operator action — one needs a parent assigned, the other needs
  the link investigated.
- **Nothing discovered through connected-space resolution is scored, mapped,
  or packeted.** It exists solely to complete parent chains for Stage 02's
  hierarchy diagram (§8 of this document; Stage 01 step 11; Stage 02 step 9)
  and is excluded from every count this document's §2–§4 govern.
