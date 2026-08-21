---
name: qa-orientation
description: >-
  Gives a new QA engineer the lay of the land for an unfamiliar project — what the app is
  and who it's for, its tech stack, how it's tested, how it's deployed/CI'd, and what QA
  conventions and coverage already exist. Narrates a briefing and saves it as a snapshot to
  tests/docs/qa-orientation.md — the only file this skill touches. Use for "orient me on
  this project", "give me the lay of the land", "what is this app", or when a QA engineer
  is new to a repo and wants to get up to speed before touching it. Related: qa-pipeline.
argument-hint: ""
disable-model-invocation: true
---

<objective>
A QA engineer new to a repo either burns an hour re-deriving stack/conventions/coverage by
hand, or starts writing tests against assumptions nobody checked. This skill explores the
repo once, narrates a briefing, and saves a structured snapshot so neither has to happen
again — including a machine-readable conventions block that `qa-pipeline` reads directly
instead of re-deriving the same facts.
</objective>

## Core Principles
1. **Trace every claim to something you actually read.** No guessing at purpose, stack, or
   deployment from naming conventions alone — a wrong assumption here propagates into every
   skill that trusts this snapshot.
2. **Skip a section explicitly rather than pad it.** If a project genuinely has no signal
   for a section, say so briefly and move on — inventing content is worse than a gap.
3. **Never present a default as if the project chose it.** The structured fields below have
   a strict source priority (`AGENTS.md` > discovered from repo > toolkit default) precisely
   so a downstream skill can tell a team decision from a guess.

This is otherwise read-only reconnaissance: don't create, edit, or delete anything except
`tests/docs/qa-orientation.md`.

## 1. What the app is
Read the root `README.md` and skim `package.json` (name, description, main scripts) plus top-level source folders. Summarize: what does this app do, what problem does it solve, and who is it for? A sentence or two, in plain language — not a feature list.

## 2. Tech stack
From `package.json` dependencies (or the equivalent manifest — `pyproject.toml`, `go.mod`, etc.) and config files (`next.config.js`, `vite.config.ts`, framework-specific files), identify: language, framework(s), major libraries, database/backend if visible. Keep this to the stack that actually matters for testing — not every dependency.

## 3. Test stack and conventions
Read `AGENTS.md` if present (this is the QA conventions contract other skills in this toolkit, like `qa-pipeline`, rely on) — summarize base URL, folder structure, selector strategy, naming conventions. If `AGENTS.md` is missing, say so explicitly — don't treat it as blocking; the required fields still get resolved below. Also check for a test runner config (`playwright.config.ts`, `jest.config.js`, etc.) and note what commands run tests.

## 4. Existing QA coverage
If `tests/docs/test-strategy.md` and `tests/docs/test-cases.md` exist, summarize: scope/risk areas from the strategy doc, and roughly how many test cases exist and what areas they cover (skim IDs/titles, don't enumerate every one). Note any obviously stale or thin areas. If these docs don't exist yet, say coverage isn't documented yet and that `qa-pipeline` can bootstrap them.

## 5. Deployment and CI/CD
Look for `.github/workflows/*.yml`, `.gitlab-ci.yml`, `Dockerfile`, `vercel.json`, `netlify.toml`, or similar. Summarize: how does this get deployed, what runs in CI (lint/test/build steps), and whether tests are gating merges/deploys. If nothing is found, say so — don't guess.

## 6. How to run it locally
Pull the dev-server command from `AGENTS.md` ("App base URL (dev)") or `package.json` scripts, and the test-run command. Give the QA engineer the actual commands to get the app and its tests running.

## Close
End with a short "where to look next" pointer list (e.g. `AGENTS.md` for conventions, `tests/docs/test-strategy.md` for scope, `/qa-pipeline` to extend coverage) — not a restatement of everything above.

## Structured fields
Before the narrative, resolve this exact block — other skills in this toolkit (`qa-pipeline` and future ones) read these fields so they never have to re-derive them, and so they work whether or not the project has `AGENTS.md`. Resolve each field in this priority order, and tag which one won:

1. `AGENTS.md`, if present — authoritative, it's a human decision.
2. Discovered directly from the repo (`package.json` scripts, config files) — a fact, not a decision.
3. Toolkit default — only for fields that are genuinely undecidable from the repo (e.g. selector strategy, naming convention). Never present a default as if the project chose it.

Required fields, using these exact labels so they stay grep-compatible with `AGENTS.md`'s format:

```
- App base URL (dev): <url>  [source: AGENTS.md | discovered | default]
- Test runner: <e.g. @playwright/test>  [source: ...]
- Test command: <e.g. npx playwright test>  [source: ...]
- Folder structure: <brief, e.g. tests/e2e, tests/api, tests/docs>  [source: ...]
- Selector strategy: <e.g. ARIA-role locators preferred>  [source: ...]
- Naming conventions: <test file / test title convention>  [source: ...]
```

If a field truly can't be resolved even with a default (e.g. no test runner exists at all yet), write `not found` rather than omitting the line — downstream skills should be able to rely on every field being present, even if empty.

## Save the snapshot
Write the structured fields block, then the full narrative briefing (sections 1–6, in order), to `tests/docs/qa-orientation.md`, replacing any file already there wholesale — this is a point-in-time snapshot, not a hand-maintained doc, so it always fully regenerates rather than merges with what's there. At the top, include a header noting it was generated by `qa-orientation` on today's date and will be overwritten on the next run — don't hand-edit it. Create `tests/docs/` if it doesn't exist yet.

## Verification
- `test -f tests/docs/qa-orientation.md` — the snapshot file exists.
- `grep -c "\[source:" tests/docs/qa-orientation.md` returns `6` — all six structured fields are present and tagged with a source.
- Spot-check one claim in the narrative (e.g. the tech stack line) against the file you read it from — it should be traceable, not paraphrased from memory.

## Definition of done
The briefing is complete when all of the following hold — check them off before ending your turn:

- Every section (1–6) was either answered from evidence found in the repo, or explicitly marked as missing/not applicable (never silently skipped).
- Every claim traces to something you actually read (a file, a config, a script) — no guessing at purpose, stack, or deployment from naming conventions alone.
- All six structured fields are present with a source tag (`AGENTS.md` / `discovered` / `default`), even if a value is `not found` — never omitted.
- The QA engineer has concrete, copy-pasteable commands to run the app and run the tests (or an explicit statement that none could be found).
- Any gap that blocks QA work — missing `AGENTS.md`, no test docs, no discoverable test command — is called out plainly, not buried.
- The same briefing was written to `tests/docs/qa-orientation.md`, dated and marked as a regenerated snapshot. No other file in the repo was created, edited, or deleted.

## Related Skills
- **qa-pipeline** — reads this skill's structured fields block as its fallback source of project conventions whenever the target repo has no `AGENTS.md`; run this skill first on a repo that has neither.
