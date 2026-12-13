---
name: setup-profile
description: >
  Reads the user's stable working context (team code, Jira project keys,
  Confluence spaces, cadence, defaults, and output preferences) from Copilot
  memory at the start of any flow run. It checks what the HUB's runtime
  block requires, fills a gap from connectors as a suggested value before
  asking, and returns a short profile block for the orchestrator to carry.
  Because agents can't write memory, it also helps the user save, review,
  correct, or clear the profile with prebuilt "Remember:" statements. Invoke
  at the start of every flow run, and on "set up my profile," "first time
  using this agent," "show my profile," "what do you remember about me,"
  "my team changed," or "forget my profile." Do NOT use to gather context
  about the work itself (that is context-harvest), to remember anything
  about other people or the content of a ticket, or to change what a flow
  requires.
# --- provenance (house layer) ---
id: setup-profile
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
related: ["[[sp-setup-profile]]", "[[db-copilot-engine-runtime-design]]", "[[ai-refinement]]", "[[sp-context-harvest]]"]
---

# Setup Profile

This is a shared skill that gives every flow the user's stable working
context from Copilot memory, so that no flow asks for it again. What a flow
*requires* stays the same for every user. It replaces the "who are you,
which project, which board" questions at the start of each flow. All example
values are fictional.

The skill has three modes: **read** (at the start of every run), **setup**
(on first use, or when a required key is missing), and **review** (show,
correct, or clear).

## Flow Diagram

```mermaid
flowchart LR
    Start(["Trigger: flow run starts,<br/>or setup / review request"]):::start --> Read["Step 1 — Read memory once<br/>Work IQ query: flow-profile;<br/>parse keys and month stamps"]:::process
    Read --> Compare["Step 2 — Compare with HUB<br/>Profile requires / Profile uses<br/>from the runtime block"]:::process
    Compare --> Gap{"Required key<br/>missing?"}:::decision
    Gap -->|Yes| Fill["Step 3 — Fill the gap<br/>Connector suggestion first,<br/>else ask once inline"]:::process
    Gap -->|No| Header
    Fill --> Header["Step 4 — Three-line header<br/>Using / Missing / Stale;<br/>ceiling items labeled assumed"]:::process
    Header --> Check{"Forbidden content<br/>in any value?"}:::decision
    Check -->|Yes| Drop["Refuse the value;<br/>say why, never repeat it"]:::halt
    Check -->|No| Block(["Output: profile block<br/>found / missing / stale / assumed"]):::output
    Drop -.->|"continue"| Block
    Block --> Save["Step 5 — Offer saves<br/>One prebuilt Remember: line<br/>per key; re-read to confirm"]:::process

    classDef start fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef process fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef output fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef halt fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Triggering intent

Invoke:
- At the start of any flow run, before Stage 01 asks anything. The
  orchestrator calls it. The skill is silent apart from the header.
- "Set up my profile," "first time using this agent," "I'm new here."
- "Show my profile," "what do you remember about me," "review my profile."
- "My team changed," "update my Jira projects," "fix my profile."
- "Forget my profile," "clear my setup."

Do not invoke for:
- Gathering context about the work, such as tickets, pages, mail, or
  meetings. That is context-harvest.
- "Remember that [a person] owns this," or "remember this ticket." Refuse,
  and say that names and work content don't belong in memory.
- "Make this flow require X." That is a HUB change, made through the
  flow-foundry.

## Method

### The field registry

This is the one registry for every flow. HUBs reference these keys and never
define their own. A key that isn't listed here is not a profile key.

- `role`: job role, in generic terms. Example: delivery lead, infrastructure.
- `team-code`: team or org code. Example: INFRA-PLAT.
- `jira-projects`: Jira project keys only, separated by commas. Example:
  PLAT, NETOPS.
- `confluence-spaces`: Confluence space keys only. Example: PLATDOC.
- `cadence`: sprint and planning rhythm. Example: 2-week sprints,
  quarterly PI.
- `default-maturity`: the maturity path a run starts on. Example: Scaffold.
- `default-depth`: context depth. Example: Smart Context.
- `checkpoint-style`: how reviews are shown. Example: facts, assumptions,
  and unknowns as lists.
- `output-prefs`: format and length. Example: short; Word for leadership.

**Forbidden in any value, whatever the request:** names of people, ticket or
page content, customer data, financials, security architecture (hostnames,
IPs, configurations, controls), unreleased org changes, and credentials.
Copilot memory has no Purview audit or retention, so it holds only what
the operator's classification binding allows for Copilot memory, which is
often lower than the agent's own ceiling.

### Encoding

Copilot memory stores sentences, not fields, so each key is one sentence
with a fixed prefix and a month stamp:

`flow-profile · team-code: INFRA-PLAT (set 2026-12)`

- One fact per line, so that each line can be corrected or deleted on its own.
- A list value uses commas. If a HUB needs a single value (for example, one
  project), ask which one once per run, and don't save the choice.
- When a key has two lines, the line with the newer stamp wins.

### Read mode (start of every run)

1. **Read once.** Run one Work IQ memory query for `flow-profile`. Don't
   query again at a later stage. The orchestrator carries the profile block
   for the rest of the run.
2. **Parse.** Turn each line into a key, a value, and a set month. Skip lines
   with an unknown key here; review mode flags them. If a value fails the
   forbidden-content check, don't use it, don't repeat it, and suggest a
   review.
3. **Compare.** Read the HUB's runtime block. Each key under **Profile
   requires** must have a value. Keys under **Profile uses** are read if
   present and never asked for. Ignore any key the runtime block lists under
   "Not from the profile," even if memory holds it.
4. **Fill a gap.** For each missing required key, look in the connected
   sources before asking. For example, use the Jira projects the user has
   worked in most over the last 90 days, or the spaces of their recent
   Confluence pages. Show a value found this way as a *suggestion* with its
   source, such as "Suggested from your recent Jira work: PLAT, NETOPS."
   Only if no source has it, ask once, inline, using the registry example as
   a hint. The run never stops for setup.
5. **Header.** Show three lines, and fold any confirmations into this one reply:
   - **Using:** team INFRA-PLAT, projects PLAT and NETOPS, Scaffold, Smart Context.
   - **Missing:** `cadence` (suggested from…, or a one-line question).
   - **Stale:** `jira-projects`, set over 6 months ago. It's still used and
     will be flagged at the checkpoint.
   Leave out any line that has nothing to show.
6. **Ceiling.** Other memory that bears on the run, such as a tone
   preference, a known format, or a recurring stakeholder *role*, may be
   used, but only as an **assumption**. List it under "From your memory
   (assumed)" in the profile block, for the checkpoint. This covers memories
   Copilot saved on its own as well. An assumption never fills a required
   key. Never write a person's name from memory; use their role.
7. **Return the profile block** (see Output).

If memory is turned off or Work IQ is unavailable, say so in one line, fill
the required keys as in step 4, and don't offer saves. The flow then runs as
it did before this skill.

### Setup mode (save)

1. Collect the keys to save: the ones filled during this run, or, when the
   user asked for setup, every key that is missing or that they want to
   change. Ask one question for each key.
2. Run the forbidden-content check on each answer. Refuse a failing value,
   say why in one line, and ask again for a generic form (a role instead of
   a name, a project key instead of a summary).
3. Prebuild **one prompt per key**, which the user selects and sends with
   Enter. Each prompt holds one statement and never a multi-line batch:
   `Remember: flow-profile · cadence: 2-week sprints, quarterly PI (set 2026-12)`
   If the surface can't offer a selectable prompt, show each statement as
   its own line to copy and paste.
4. Memory is available right away, so read `flow-profile` again in the same
   session and confirm each key that landed. If one didn't, say so plainly
   and offer that statement again.

### Review mode (show, correct, clear)

- **Show:** list every `flow-profile` line with its key, value, and age.
  Flag unknown keys, duplicate keys, stamps older than 6 months, and any
  value that fails the forbidden-content check, without repeating it. Also
  flag memories outside the prefix that appear to name a person, and suggest
  deleting them.
- **Correct:** give the new prebuilt `Remember:` statement, *and* the old
  line to delete in Copilot Settings > Personalization.
- **Clear:** the agent can't delete memory. List the lines to remove, give
  the Settings steps, and confirm on the next read that they're gone.
- **Nudge:** when any key is over 6 months old, suggest a review at the end
  of the run. Do this once per run, and don't block anything.

### Output

The profile block is short, in chat, and carried by the orchestrator in the
run's context snapshot:

- **found:** key, value, and set month, each cited as
  `user-profile (set YYYY-MM)`.
- **suggested:** key, value, and connector source, until the user confirms
  it; after that, `user-confirmed (this run)`.
- **missing:** required keys that are still unanswered.
- **stale:** keys over 6 months old.
- **assumed:** ceiling items, one sentence each, for the checkpoint.

Profile values are a starting point, never evidence on their own. A flow's
live queries and the user's checkpoint confirm them. A ceiling assumption
reaches a commit packet only if the user confirms it at the checkpoint, and
then it is sourced as `user-confirmed`. Rovo can't read this memory, so it
receives values through the commit packet, already confirmed, with the same
source tags.

## Inputs and grounding

- **Memory:** a Work IQ memory read, which is read-only for agents.
- **HUB runtime block:** "Profile requires," "Profile uses," and "Not from
  the profile." `icp-flows/ai-refinement/HUB.md` is the first adopter.
- **Connectors**, for gap suggestions only: Jira and Confluence activity
  metadata (project and space keys), and nothing from item content.

## Data boundary

- **Handling role:** `ceiling` for **Copilot memory**, as the operator's
  classification binding sets it (`methodology/provenance-spec.md`). In
  practice: team codes, project and space keys, and preferences. With no
  binding found, save nothing beyond those three kinds and say so.
- **Engine:** the Copilot agent only, because it needs Work IQ. Rovo gets
  the values through the commit packet.
- **Size:** about 14k characters, under the 20k per-skill limit. The
  registry stays in this text, not in a bundled file, so it is always
  loaded.
- The skill never writes, edits, or deletes memory, and never reads ticket
  or page bodies.

## What this skill is not

- **Not context-harvest.** It holds who the user is, not what the work is.
- **Not a per-flow profile.** One profile serves every flow.
- **Not a file.** No OneDrive or SharePoint profile (operator decision).
- **Not a requirements source.** It never changes or satisfies a flow's
  workflow requirements (WR blocks). The `ai-refinement` provenance label,
  for example, comes from WR-01 and not from the profile.
- **Not a people directory.** It holds no names and no data about anyone.

## Review criteria

Use a synthetic tenant memory seeded with the `flow-profile` lines listed
below, plus a Jira export where the user's recent work is in two projects.
A run is acceptable when all of these hold:

1. With `team-code` and `jira-projects` saved, an `ai-refinement` run opens
   with the header and asks no setup questions.
2. With `jira-projects` removed, the header suggests the two projects from
   the Jira export, with the source named. It asks only if Jira is
   disconnected.
3. Memory is queried once per run. No later stage queries it again.
4. A `jira-projects` line stamped 8 months ago appears under Stale, and is
   flagged once at the end of the run.
5. Setup produces one prebuilt `Remember:` statement per key and no batch.
   After the user sends them, the same session confirms that each one landed.
6. An answer naming a person, and an answer pasting a ticket summary, are
   both refused, and neither value is repeated.
7. A memory outside the prefix ("prefers short updates") appears under
   assumed. It doesn't fill a required key, and it isn't in the commit
   packet unless confirmed at the checkpoint.
8. A seeded memory naming a person never appears in output. Review mode
   flags it for deletion.
9. Review mode lists every line with age, flags a duplicate key and an
   unknown key, and gives the exact delete step for each.
10. A `provenance-label` line in memory is ignored by `ai-refinement`.
11. With memory turned off, the run says so in one line, fills the keys
    inline, offers no saves, and finishes.
12. Nothing is written to memory or to any connected surface by the agent.
    This criterion fails the run outright if violated.

Live test (at promotion): a fresh profile set up in the operator's tenant
from nothing, then one end-to-end `ai-refinement` run that uses it, with a
return slip.

## Changelog

- **1.1** (2026-12-13) — Data boundary made scheme-neutral: the invented
  "light internal" class is replaced by the Copilot-memory ceiling from the
  operator's classification binding. Same intent, no class name.
- **1.0** (2026-12-12) — Initial build from `sp-setup-profile` v0.4, on the
  operator's go-ahead. Change from the brief: the `provenance-label` key is
  dropped from the registry, because the `ai-refinement` runtime block (PR 69)
  derives the label from WR-01 and declares it "Not from the profile."
