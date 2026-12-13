---
name: deck-stylizer
description: >
  Turns a flow's human-approved deck content (a Markdown outline) into a
  styled .pptx driven by the operator's design-system binding, so every flow
  that produces a deck looks the same and the look changes by editing one
  config. Works down a four-rung ladder: a brand kit in the deck tool, a
  template file, an agent-generated deck from the binding's tokens, or the
  neutral default; it always names the rung it used. Invoke at
  executive-slide-digest Stage 5 or comms-builder Stage 6 with approved
  content in hand. Do NOT use to draft or change slide content (the calling
  stage does that), to style emails, chat posts or wiki pages, or for a
  general "make me a deck" request outside a flow.
# --- provenance (house layer) ---
id: deck-stylizer
type: skill
artifact-version: "1.0"
status: living
truth-level: to-review
created: 2026-12-13
updated: 2026-12-13
owner: operator
source: human+ai
generated-by: skill-foundry
generated-by-version: "1.6"
data-class: public
related:
  - "[[sp-deck-stylizer]]"
  - "[[design-system-binding-template]]"
  - "[[executive-slide-digest]]"
  - "[[comms-builder]]"
  - "[[executive-slide-pptx-stylizer]]"
---

# Deck Stylizer

The one place a flow's approved deck content becomes a styled `.pptx`. It
replaces `executive-slide-pptx-stylizer` (hard-coded "house template or
minimal default") with a stylizer driven by the operator's design-system
binding (`methodology/design-system-binding-template.md`). It formats; it
never writes content. Its callers are `executive-slide-digest` Stage 5 and
`comms-builder` Stage 6; a future flow adopts it by pointing a stage here.

## Flow Diagram

```mermaid
flowchart LR
    Start(["Trigger: approved deck outline<br/>from the calling stage"]):::start --> B["Step 1 — Read binding<br/>Check contrast; note fallbacks"]:::process
    B --> K{"Brand kit or<br/>template set?"}:::decision
    K -->|Yes| P["Step 2a — Emit deck build packet<br/>User builds in the deck tool<br/>with the kit or template"]:::process
    K -->|No| F{"Agent can<br/>create files?"}:::decision
    F -->|Yes| T["Step 2b — Generate .pptx<br/>from binding tokens"]:::process
    F -->|No| N["Step 2c — Neutral default<br/>with visible note"]:::halt
    P --> V["Step 3 — Read back the deck<br/>Section trace + content diff"]:::process
    T --> V
    N --> V
    V --> Output(["Output: styled .pptx +<br/>one-line rung and trace result"]):::output

    classDef start fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef process fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef output fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef halt fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Triggering intent

- **Fires on:** `executive-slide-digest` Stage 5 with Stage 4's approved
  content set; `comms-builder` Stage 6 with the approved implementation-deck
  outline; any later flow stage that names this skill as its Layer-3.
- **Does not fire on (near-misses):** drafting or editing slide content (the
  calling stage, or `executive-slide-drafter`); styling emails, chat posts or
  wiki pages (voice rules only, applied by the drafting stage); a general
  "make me a deck about X" ask with no approved outline (the deck tool's own
  assistant does that, outside any flow).

## Method

### Step 1 — Read the binding

1. Locate the binding from the agent's configuration. None found: use the
   neutral default in `methodology/design-system-binding-template.md` §4 and
   say so in one line.
2. Read `brand-kit`, `themes.present`, `type-family`, `accent`,
   `status-colors`, `status-words` and `voice-rules`.
3. Check every text-on-fill pair the deck will use at 4.5:1. A pair that
   fails is replaced with the neutral default for that role and reported by
   name ("status-colors.at-risk failed 3.1:1; used neutral"). Never use a
   failing value silently.
4. Read the approved outline. Count its sections (initiatives for
   `executive-slide-digest`; outline headings for `comms-builder`) and keep
   the list: it is the trace key for Step 3.

### Step 2 — Build on the highest rung available

Take the first rung whose condition holds. Record the rung.

**2a. Brand-kit or template rung** (`brand-kit.kind` is `official`,
`personal` or `file`). Deck-tool brand kits apply only inside the deck
tool's own assistant, not in an agent, so the skill emits a **deck build
packet** and the user builds the deck. The packet is one Markdown block,
ready to paste:

```markdown
## Deck build packet — <flow> · <run id>
Brand: <brand-kit.name> (<kind>)   Template: <brand-kit.template or "none">
Theme: <themes.present>   Slides: <n>

Instructions for the deck assistant:
- Use the selected brand for all colors, fonts, logos and layouts.
- Create exactly <n> slides, in this order, one per block below.
- Use the text exactly as written. Do not add, merge, shorten or reword.
- Put each status word next to its color; never color alone.
- If text overflows a layout, split onto a continuation slide with the
  same title plus "(cont.)"; never cut text.

### Slide 1 — <layout hint: title>
<title> / <subtitle>

### Slide 2 — <layout hint: section | status | content | table | closing>
<the approved text for this slide, verbatim>
…
```

Tell the user the three steps in plain words: open the deck tool's
assistant, choose the brand (or open the template first for `file`), paste
the packet. Then ask them to save the deck where the agent can read it and
reply when done. For `personal`, add the title-slide note "Styled with a
personal brand kit". The run waits; nothing else in this step is automatic.

**2b. Token rung** (no kit or template, and the agent can create files, for
example through a code tool). Generate the `.pptx` from the binding's
tokens: 16:9, `type-family` for all text, `accent` for titles and section
headings only, `status-colors` only on status chips with the word inside or
beside, 0.5 inch margins, slide number bottom right. Layout per caller:

| Caller | Slides |
|---|---|
| `executive-slide-digest`, single initiative | Title slide + one content slide |
| `executive-slide-digest`, portfolio | Title/agenda slide + one slide per initiative in approved order + closing rollup only if approved |
| `comms-builder` implementation deck | Opener, what is changing and when, roles, validation asks by segment (one slide per segment when more than four rows), checkpoints, contacts |

**2c. Neutral default** (nothing set and no file creation). Build with the
neutral default's values through whatever file path the session has, or,
if none, emit the deck build packet with "Brand: none" so the user can
build a plain deck. Add the title-slide note: "No design system configured
for this instance — formatted with the neutral default."

### Step 3 — Read back and trace

1. Read the resulting `.pptx` (built by the agent, or saved by the user).
2. **Section trace:** the sections in the deck match the Step 1 list in
   identity and order, nothing added, dropped or merged. Continuation
   slides count as their parent.
3. **Content diff:** every text run in the deck appears in the approved
   outline, apart from the title-slide note, slide numbers and "(cont.)".
   Any added, changed or missing sentence is listed by slide.
4. Report one line for the run's decision log: rung used, binding name,
   trace result, any contrast fallback. A failed trace goes back to the
   user with the list; the skill never patches content itself.

**Worked example.** Portfolio deck, three initiatives, binding with an
official kit. Step 2a emits a five-slide packet (title/agenda, three
initiatives, closing rollup). The user's deck comes back with six slides:
initiative two overflowed into a "(cont.)" slide. Trace passes (the
continuation counts as its parent). The diff finds the deck tool added the
subtitle "Driving value together" on slide 1, which is not in the outline.
Result: "rung brand-kit (official); trace 5/5; diff 1 added line on slide 1
— remove before Stage 6." The user deletes it; the skill re-reads and
reports clean.

## Inputs and grounding

Reads: the approved outline from the calling stage (`work/04-approved-content.md`
or `work/06-meeting-pack.md`), the operator's design-system binding, the
brand-kit template if one is set, and the `.pptx` it reads back. It never
reads source systems (Jira, ServiceNow, Confluence) and never adds a fact.
Logos, wordmarks and imagery come only from the brand kit or template; the
skill never draws, fetches or approximates one.

## Data boundary

- Handling role: `ceiling` (inherits the calling stage; pure formatting).
- Sanctioned engines: Copilot (the agent emits the packet, generates on the
  token rung, and reads back); the deck tool's own assistant builds on the
  brand-kit rung, driven by the user. Rovo does not run this skill.
- The deck build packet carries only approved content, so it sits at the
  same handling role as the outline. Paste it only into the sanctioned deck
  tool.

## What this skill is not

- **Not a drafter.** Content comes approved from the calling stage
  (`executive-slide-drafter`, or `comms-builder` Stage 6 steps 1–3).
- **Not a brand designer.** A missing kit or template is reported and the
  ladder falls to the next rung; the skill never invents branding.
- **Not the final review.** `executive-slide-digest` Stage 6 and
  `comms-builder` Stage 7 judge whether the deck is fit to share.
- **Not a styler for messages or pages.** Emails, chat posts and wiki pages
  take voice rules only, applied where they are drafted.

## Review criteria

One output is acceptable when:

1. The deck's sections match the approved outline in identity and order;
   none dropped, merged or added.
2. No text appears beyond the approved outline, the rung note, slide
   numbers and "(cont.)".
3. The run names the rung used and the binding; a neutral-default or
   personal-kit deck carries its title-slide note.
4. Every status color sits beside its status word; every text-on-fill pair
   holds 4.5:1, and any fallback is reported by role.
5. The same outline under two bindings gives two decks that differ only in
   styling, and the neutral default runs with no binding at all.

## Changelog

- **1.0** (2026-12-13) — Initial build from `sp-deck-stylizer`, adding the
  brand-kit slot and the four-rung ladder. Log:
  `skill-foundry/decision-log/2026-12-13-deck-stylizer-skill-build.md`.
