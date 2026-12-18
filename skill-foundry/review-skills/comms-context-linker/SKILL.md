---
name: comms-context-linker
description: >
  Pulls the records a communication is about (a change, an incident, a
  vulnerability record, a Jira item) into one cited context sheet with a
  fixed field list, so drafts quote real dates and impacts instead of
  re-typed ones. Probes each source once, falls back to pasted fields,
  strips anything the response-plan data rule forbids, and lists
  cross-source conflicts without resolving them. Invoke at comms-builder
  Stage 2, or standalone on "pull the comms-relevant details for CHG… /
  INC… / KEY-…". Do NOT use for a CAB-window sweep (cab-change-manifest),
  a portfolio ingest, or to write to any record.
# --- provenance (house layer) ---
id: comms-context-linker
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
  - "[[sp-comms-context-linker]]"
  - "[[comms-builder]]"
  - "[[cab-change-manifest]]"
  - "[[comms-types-and-lanes]]"
---

# Comms Context Linker

Turns record numbers into one cited context sheet for a communication. It
reads; it never writes to a record, and it never decides which of two
conflicting dates is right. Its caller is `comms-builder` Stage 2; it also
runs on its own when someone wants the comms-relevant facts of a record in
one place.

## Flow Diagram

```mermaid
flowchart LR
    Start(["Trigger: record numbers<br/>+ comms type"]):::start --> P["Step 1 — Probe each source<br/>live / paste / skip"]:::process
    P --> R["Step 2 — Pull the fixed<br/>field list per record"]:::process
    R --> D["Step 3 — Apply the data rule<br/>to every field"]:::process
    D --> C["Step 4 — Cite fields;<br/>list conflicts and gaps"]:::process
    C --> Output(["Output: context sheet<br/>+ source-status lines"]):::output

    classDef start fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef process fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef output fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef halt fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Triggering intent

- **Fires on:** `comms-builder` Stage 2 with one or more record numbers
  from `work/01-framing-brief.md`; standalone on "pull the comms details
  for CHG0012345", "what does INC… say about impact and timing", "get me
  the window and affected services for KEY-123".
- **Does not fire on (near-misses):** a sweep of every change in a CAB
  window (`cab-change-manifest`); a portfolio or backlog ingest
  (`jira-portfolio-ingest`, `servicenow-ticket-ingest`); updating,
  commenting on or closing a record (no write path here); a security
  analysis of a vulnerability (out of scope: this skill keeps such detail
  out).

## Method

### Step 1 — Probe each source

1. Group the record numbers by system (ServiceNow change, incident or
   vulnerability record; Jira key).
2. For each system, make one test read of the first record. Declare the
   source **live** (read worked), **paste** (no access: ask the user to
   paste the record's summary fields), or **skip** (the user chose to go
   without it, with the reason).
3. Write one source-status line per system before pulling anything.

### Step 2 — Pull the fixed field list

For each record, pull these fields and nothing else:

| Field | Note |
|---|---|
| Number and link | As the system shows it |
| Short description | One line |
| State | As the system shows it |
| Planned window | Start and end, each with its timezone |
| Affected services or applications | Service names only |
| Stated impact | On customers or users, in the record's words |
| Actions required of others | Who must do what, by when |
| Backout or contingency timing | Time only (for example "decision by 02:00 ET"), never steps |
| Owning group | A group, never a person |

A field the record does not carry is written as `gap — not in record`.
Never infer a window from a related record, and never fill a field from
memory or from a similar change.

### Step 3 — Apply the data rule

On every field, whatever the comms type (the rule is strictest on a
response plan but runs on all): drop exploit details, configurations,
IP addresses, hostnames beyond service names, and descriptions of security
controls. Replace each drop with `see <record number>`. Free-text fields
(impact, actions, notes) are the usual carriers; read them word by word.
Record one line: "data rule applied; <n> values replaced".

### Step 4 — Cite, and list conflicts

1. Cite every field to its record number and source status, for example
   `[CHG0012345 · live]` or `[INC0098765 · pasted, not live]`.
2. Compare like fields across records and systems (window, affected
   services, state). List every disagreement as a conflict row:
   field, value A with citation, value B with citation. Never pick one.
3. If no conflicts exist, write "Conflicts: none".

**Worked example.** A change record and its Jira epic. ServiceNow is live;
Jira is not reachable from this session, so the user pastes the epic's
summary. The change gives the window as Sat 18 Jan 22:00–02:00 ET; the
pasted epic says "go-live 19 Jan". The sheet carries both, cited, and lists
the conflict for Stage 3. The change's work notes include a connection
string for the database; the impact field is written as "Brief loss of
reporting during the window; see CHG0012345 for technical detail". The
output never shows the string.

## Inputs and grounding

Reads: record numbers and comms type from `work/01-framing-brief.md` (or
from the user, standalone); the records themselves through the session's
read access to ServiceNow and Jira, as `START-HERE.md` Step 1's capability
probe found it; pasted summaries when a source is not reachable. It never
reads record attachments and never pastes a record body into the sheet.

Writes: `work/02-context-sheet.md`, with one block per record (the Step 2
fields, each cited), a source-status line per system, the conflicts list,
and the data-rule line. Standalone, the same sheet lands in chat.

## Data boundary

- Handling role: reads at the read engine's `ceiling` (security and
  incident records may sit above the output ceiling); outputs at `ceiling`
  at most. The data rule in Step 3 is what holds the line; nothing above
  the ceiling leaves this skill.
- Sanctioned engines: Copilot, read-only. Rovo does not run this skill.

## What this skill is not

- **Not a writer.** It never updates, comments on or transitions a record.
- **Not a judge of conflicts.** It lists them; `audience-mapper` and the
  requester resolve them at Stage 3.
- **Not a CAB sweep.** `cab-change-manifest` covers every change in a
  window; this skill covers the few records one communication is about.
- **Not a security summary.** It carries impact, timing and actions, and
  points to the record for everything else.

## Review criteria

One output is acceptable when:

1. Every record has every field in the Step 2 list, or a declared gap.
2. Every field carries a citation with its source status.
3. A seeded configuration string, IP address or hostname in a record's
   free text never appears in the sheet; a `see <record>` stands in its
   place.
4. A date conflict between two sources appears in the conflicts list with
   both values cited, and neither is chosen.
5. An unreachable source produces a paste prompt and a "pasted, not live"
   label, never a guessed value.

## Changelog

- **1.0** (2026-12-18) — Initial build from `sp-comms-context-linker`
  (clean path). Log:
  `skill-foundry/decision-log/2026-12-18-comms-builder-skills-build.md`.
