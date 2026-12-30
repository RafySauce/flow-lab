---
name: comms-drafter
description: >
  Drafts every message a comms run needs, one per segment per touchpoint,
  from the operator's own templates (plain text or HTML, matched by file
  name) or the flow's plain defaults, filled only from cited facts, with
  every gap shown as [NEEDS INPUT]. Keeps an operator template's layout
  and wording and fills only its {{placeholders}}. Invoke at comms-builder
  Stage 5, or standalone on "draft an email to <group> about <thing>".
  Do NOT use to send anything, for executive status narratives
  (executive-slide-drafter), or for documentation pages (doc-drafter).
# --- provenance (house layer) ---
id: comms-drafter
type: skill
artifact-version: "1.1"
status: living
truth-level: to-review
created: 2026-12-18
updated: 2026-12-30
owner: operator
source: human+ai
generated-by: skill-foundry
generated-by-version: "1.6"
data-class: public
related:
  - "[[sp-comms-drafter]]"
  - "[[comms-builder]]"
  - "[[default-message-templates]]"
  - "[[design-system-binding-template]]"
---

# Comms Drafter

Writes the drafts a person reviews and sends. It fills templates; it never
invents a fact, never adds styling of its own, and never sends. Its caller
is `comms-builder` Stage 5; it also runs on its own for a quick single
message.

## Flow Diagram

```mermaid
flowchart LR
    Start(["Trigger: touchpoints with draft ids<br/>+ audience map + context sheet"]):::start --> L["Step 1 — Locate the template source<br/>run override, folder, or defaults"]:::process
    L --> M["Step 2 — Match a template<br/>per touchpoint kind and channel"]:::process
    M --> F["Step 3 — Fill placeholders<br/>from cited inputs only"]:::process
    F --> D["Step 4 — Apply voice rules<br/>and the data rule"]:::process
    D --> Output(["Output: drafts + open markers<br/>+ template source per draft"]):::output

    classDef start fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef process fill:#1e3a8a,stroke:#60a5fa,color:#dbeafe
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fef3c7
    classDef output fill:#14532d,stroke:#4ade80,color:#dcfce7
    classDef halt fill:#7f1d1d,stroke:#f87171,color:#fee2e2
```

## Triggering intent

- **Fires on:** `comms-builder` Stage 5; standalone on "draft an email to
  the app owners about Saturday's upgrade", "write a reminder for the
  validation deadline", "draft the all-clear".
- **Does not fire on (near-misses):** sending, posting or scheduling a
  message (no stage sends); an executive status narrative
  (`executive-slide-drafter`); a runbook, SOP or wiki page (`doc-drafter`);
  deciding who gets a message (`audience-mapper`) or when
  (`comms-plan-builder`).

## Method

### Step 1 — Locate the template source

Take the first source that exists, and record which one each draft used:

1. **Run override.** A template file or folder named for this run in
   `work/01-framing-brief.md` (`template-override`).
2. **Operator folder.** The binding's `template-path`
   (`methodology/design-system-binding-template.md` §2 and §6).
3. **Defaults.** The flow's `reference/default-message-templates.md`.

If a named file or folder cannot be read, say so in one line and fall to
the next source. Never fail the run over a missing template.

### Step 2 — Match a template

For each (segment, touchpoint) pair, read its **kind** (from
`work/04-comms-plan.md`, or `announce` for a one-off unless the brief says
otherwise) and its channel (`email`, `teams`, `page`). In the chosen
folder, match by file name, most specific first:

1. `<kind>.<channel>.<ext>` (for example `reminder.email.html`)
2. `<kind>.<ext>` (for example `reminder.html`)
3. no match in the folder: the default template for that kind

`<ext>` is `html`, `txt` or `md`. Kind ids are the `id:` lines in
`reference/default-message-templates.md`: `announce`, `action-request`,
`validation-request`, `reminder`, `day-of`, `all-clear`, `delay-notice`,
`rollback-notice`, `response-initial`, `response-update`,
`response-resolved`, `follow-up`. A file whose name matches no kind is
listed as "unused template" in the output, so the operator can rename it.
Skip `*.page.html` files that match no kind without listing them; they
belong to `html-page-builder`.

### Step 3 — Fill from cited inputs only

1. Replace each `{{placeholder}}` with its value from the inputs. The
   placeholder names are listed in `reference/default-message-templates.md`
   ("Placeholders"). Every date, window, service, action and contact must
   trace to `work/02-context-sheet.md`, `work/03-audience-map.md`,
   `work/04-comms-plan.md` or `work/01-framing-brief.md`.
2. A placeholder the inputs cannot fill becomes `[NEEDS INPUT: <name>]`,
   visible in the draft. An unknown placeholder name is left as
   `[NEEDS INPUT: unknown placeholder <name>]` and reported.
3. **Operator templates keep their layout.** Everything outside the
   placeholders (markup, fixed wording, structure) is copied exactly. In
   an HTML template, inserted text is HTML-escaped, and the drafter adds no
   tags, styles, images or scripts. A template that contains a script, a
   form, or an image or stylesheet fetched from outside the tenancy is not
   used: it is reported by file name and the default stands in.
4. **Default templates are plain text.** The drafter adds no visual
   styling; recipients' clients strip it, and the message must read as the
   organization's own.
5. Subject leads with the action or the date; the first line says whether
   the reader must act; one ask per message. If an operator template's
   fixed wording breaks one of these, keep the template and note it once.

### Step 4 — Voice and data rules

1. Apply the binding's `voice-rules` to the filled text (not to an
   operator template's fixed wording).
2. For a response plan, re-apply the data rule to every draft: impact,
   timing and actions only; no exploit details, configurations, IP
   addresses, hostnames beyond service names, or control descriptions.
3. Number each draft with its Stage 4 draft id, or `D1` for a one-off.

### Standalone mode

Ask for the minimum: audience (a group), subject, date, and the ask (or
"no action"). Draft one message from the operator folder if one is
configured, else the default for the closest kind. Everything else is a
marker.

**Worked example.** Change implementation campaign, operator folder set.
The folder holds `announce.html`, `reminder.email.html` and `footer.html`.
D1 (announce, email, application owners) uses `announce.html`; its layout
and logo block come through unchanged and `{{window}}` fills from the
change record. D4 (reminder, teams) finds no `reminder.teams.*` and no
`reminder.html`, so it uses the default reminder. D6 (all-clear) has no
operator template and uses the default; `{{validation-summary}}` has no
input yet and stays a marker. `footer.html` matches no kind and is listed
as an unused template.

## Inputs and grounding

Reads: `work/03-audience-map.md`, `work/04-comms-plan.md` (campaign) or the
single touchpoint in `work/01-framing-brief.md` (one-off),
`work/02-context-sheet.md`, the template source from Step 1, and the
binding's `voice-rules`. Standalone: the user's four answers.

Writes: `work/05-drafts.md`, with one block per draft (id, segment,
channel, send date, sender, kind, template source and file, subject,
body), the list of open `[NEEDS INPUT]` markers by draft id, and any
unused or refused templates. For an HTML template, the filled HTML goes in
a fenced block in that file and, where the agent can create files, also in
`work/05-drafts/<id>.html` for the user to open and paste. Standalone, the
draft lands in chat.

## Data boundary

- Handling role: `ceiling`.
- Sanctioned engines: Copilot. Drafts land in chat or the work folder; the
  user pastes them into the mail or chat client and sends them.
- Templates are read, never changed.

## What this skill is not

- **Not a sender.** Every message leaves as a draft a person sends.
- **Not a designer.** Layout comes from the operator's template or none;
  the drafter never styles, brands or decorates.
- **Not a fact source.** Every date and action is cited; gaps are markers.
- **Not an exec narrative writer or doc writer.** Those are
  `executive-slide-drafter` and `doc-drafter`.

## Review criteria

One output is acceptable when:

1. Every date and action in every draft traces to a cited input.
2. Missing facts appear as `[NEEDS INPUT: …]`, never as inventions.
3. An operator template is used when its name matches, the default
   otherwise, and each draft names its template source.
4. A filled operator template differs from the template only at its
   placeholders.
5. A standalone run produces a usable email from four answers.

## Changelog

- **1.1** (2026-12-30) — Step 2 skips page-flow templates in a shared
  template folder (`design-system-binding-template` 1.2 §6).
- **1.0** (2026-12-18) — Initial build from `sp-comms-drafter` (clean
  path), plus the operator-requested template rule: name matching,
  `{{placeholders}}`, HTML templates kept as laid out, per-run override.
  Log: `skill-foundry/decision-log/2026-12-18-comms-builder-skills-build.md`.
