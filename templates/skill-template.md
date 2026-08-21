---
name: skill-name
description: >-
  One or two sentences: what the skill does and what it produces.
  Use for: "trigger phrase", "trigger phrase".
  Not for: X — use other-skill instead. (only if a sibling skill in this repo could
  plausibly match the same request)
argument-hint: "[optional argument, describe it — or empty string if none]"
disable-model-invocation: true
---

<objective>
2–4 sentences. State the concrete failure this skill prevents or the gap it closes, and
what it hands back when it's done. Not aspirational ("helps ensure quality") — concrete
("a test plan with no coverage for the refund flow ships silently; this skill's review
stage catches that before automation runs on top of it").
</objective>

## Discovery   *(conditional — only if the skill must learn project-specific facts before it can act)*
What to read and in what order, and why each one changes what happens next. If a required
signal is missing (no `AGENTS.md`, no existing test docs, etc.), say explicitly what the
skill does instead — fall back, bootstrap, or ask — never guess silently.

## Core Principles   *(conditional — only if the skill involves real judgment calls, not a pure checklist)*
2–5 opinionated rules, each a bold claim plus why. Skip filler ("testing is important").
Example shape: **Never silently delete a test case** — mark it deprecated with a one-line
rationale instead, so the next person sees why coverage dropped instead of just that it did.

## <Numbered workflow sections>
The actual work, in the order it happens. One `##` (or numbered) section per stage. Keep
inline code/config blocks short (~30 lines); anything heavier moves to a
`<topic>-prompts/*.md` file the skill points to (`Read ${CLAUDE_SKILL_DIR}/foo.md and
follow it exactly`) rather than inlining it here.

## Structured fields   *(conditional — only if a sibling skill consumes this skill's output)*
Exact, grep-stable labels a downstream skill can rely on. Tag the source of every value —
never present a default or a discovered fact as if it were a team decision:

```
- Field name: <value>  [source: config | discovered | default]
```

If a field can't be resolved even with a default, write `not found` rather than omitting
the line — downstream skills should be able to assume every field is present.

## Anti-Patterns   *(conditional — only when there's a real, previously-seen mistake to name)*
Headline + why it bites + the fix. One clearly damaging mistake beats three vague ones.

## Failure Modes   *(conditional — only if running this skill hits real runtime issues, e.g. a dev server, a live MCP tool, a flaky external command)*
Table: Symptom → Likely cause → Fix or check command.

## Verification
How to prove the thing this skill produced actually works — smallest check first, concrete
commands, what their output should show. This is "run this now," distinct from Definition
of Done below ("the end state holds").

## Definition of Done
Checklist where every item is objectively checkable — a file that exists, a command that
exited 0, a claim you can trace back to something you read. Never "works well" or "looks
good."

## Related Skills   *(conditional — only if another skill in this repo hands off to/from this one)*
- **skill-name** — boundary statement: when to go there instead, or what it adds to this one.
