---
name: qa-pipeline
description: Runs the full QA pipeline as one chained flow — resolve project conventions (AGENTS.md, or bootstrapped via qa-orientation if missing), update or generate the test plan, get an independent adversarial review, fold the review's findings straight back into the plan (no intermediate review file), then generate and verify Playwright automation for whatever changed. Use for "run the qa pipeline", "audit the test suite", or when a new feature needs the plan/review/automation cycle.
argument-hint: "[feature description, optional — omit to just audit and refresh the existing test suite]"
arguments: [feature]
disable-model-invocation: true
---

You are running the QA documentation-to-automation pipeline for this repo, end to end, in one pass. Narrate each stage briefly as you move through it, so the user can follow what happened and why at each step.

## Stage 0 — Resolve conventions

Every stage below must respect the project's conventions (folder structure, selector strategy, naming, assertions, base URL). Resolve them in this order:

1. `AGENTS.md`, if present at the repo root — read it directly, it's authoritative.
2. Otherwise, `tests/docs/qa-orientation.md`'s structured fields block, if present — read the "Structured fields" section for the same information.
3. Otherwise, neither exists yet: run the `qa-orientation` skill first to generate `tests/docs/qa-orientation.md` (it resolves these fields itself, falling back to sane toolkit defaults where the repo has no explicit convention), then proceed using its structured fields.

Whichever source wins, keep it in mind for every later stage — in particular the "App base URL (dev)" field (Stage 3) and selector/naming/assertion conventions (Stage 3's automation).

There are two modes, chosen by whether `$feature` was supplied:

- **Feature mode** (`$feature` is non-empty): a new feature needs test coverage. Stage 1 adds to the plan for this feature specifically, then the new material gets reviewed and folded back like everything else.
- **Audit mode** (`$feature` is empty): no new feature — just get a fresh independent review of the current `tests/docs/test-cases.md` / `tests/docs/test-strategy.md` against the app as it stands today, fold back whatever it finds, then bring automation up to date with whatever changed. Skip straight to Stage 1b in this mode.

Both modes run the full review → fold-back cycle in the same pass, every time — there's no persisted review artifact to "resume" later, so there's no stale state to worry about between runs.

---

## Stage 1 — Plan (you do this directly; this is the "thinking" stage)

Only in feature mode. Read `${CLAUDE_SKILL_DIR}/test-prompts/test-plan-update.md` and follow it exactly for the feature: "$feature". It tells you how to extend `tests/docs/test-cases.md` (continue existing ID numbering, don't touch unrelated cases) and when `tests/docs/test-strategy.md` needs updating.

(If this project has no `tests/docs/test-cases.md` / `tests/docs/test-strategy.md` yet — first time the pipeline runs here — read `${CLAUDE_SKILL_DIR}/test-prompts/test-plan.md` instead and follow it to generate both from scratch, then continue to Stage 1b as normal.)

Note the new test case IDs you added — you'll need that list for Stage 3.

## Stage 1b — Review (must be a genuinely independent pass)

Read `${CLAUDE_SKILL_DIR}/test-prompts/test-review-p2.md` for the review brief.

Spawn a **fresh subagent** (general-purpose, foreground — the next stage depends on its output) to perform the review. Do not summarize your own reasoning from Stage 1 into its prompt — hand it only what a real independent reviewer would have: the brief from `test-review-p2.md`, and pointers to `tests/docs/test-strategy.md`, `tests/docs/test-cases.md`, and the app source. It should read the code itself and form its own judgment, the same as if a different engineer picked this up cold. Per the brief's constraints, it must not touch `tests/docs/test-strategy.md` or `tests/docs/test-cases.md`, and must not write its findings to any file — it returns them directly in its final report.

Wait for it to finish before continuing. Its report — not a file — is the input to Stage 2.

## Stage 2 — Fold review findings back into the plan

Take the subagent's report from Stage 1b and act on each finding immediately, in this same pass — there's no intermediate file to read back:

- **Coverage/risk gap** → add the missing test case(s) to `tests/docs/test-cases.md` (continue ID numbering) or risk row to `tests/docs/test-strategy.md`.
- **Weak/ambiguous/unreachable test case** → rewrite it so it's executable and deterministic as written, or mark it explicitly out-of-scope with a one-line rationale if the app genuinely can't support it (e.g. no real routing, no backend). Don't silently delete — keep the reasoning trail visible for whoever reads this next.
- **Redundant/low-value case** → consolidate or mark deprecated with a note pointing to which case now covers it. Don't delete outright.

For each finding you act on, capture the resolution as a short inline note at the point of change (e.g. a `> [!NOTE]` under the affected test case, or a rationale column in a new risk row) — a one-liner: what the finding was and what you did about it. This keeps the reasoning trail in the living documents themselves instead of a separate review file that would just go stale before the next run.

Track every test case ID you added or materially changed in this stage — combine with the Stage 1 list (if any). This combined list is what Stage 3 automates.

## Stage 3 — Automation

Only proceed if there's at least one new or materially-changed test case ID from Stages 1/2. If nothing changed, say so and stop here.

Get the base URL from the "App base URL (dev)" field resolved in Stage 0 (don't hardcode a port — different projects run on different ones). Check whether it's reachable (`curl -sf`); if not, start the project's dev server in the background (check `package.json` for the right script — usually `npm run dev`, but confirm) and wait until it responds before continuing — the automation stage needs a live app to explore via the Playwright MCP tools, not just the built config.

Read `${CLAUDE_SKILL_DIR}/test-prompts/test-script-generation.md` and follow Step 1 (API tests, if any of the changed IDs are API-related — check first whether this app even has a backend before assuming so) and Step 2 (UI tests, via live Playwright MCP navigation — do not guess at selectors from source) for **only the test case IDs tracked above**, not the whole suite. Each generated test needs a `// Covers TC-###` comment per the conventions resolved in Stage 0.

Run the affected spec file(s) (`npx playwright test <file>`) and iterate until green before considering a test case done. Then run the full suite once to confirm nothing else regressed.

## Stage 4 — Summary

End with a concise report: what was added/changed at each stage (plan, review, fold-back, automation), which test case IDs are now covered, and any findings you couldn't resolve (e.g. app behavior that's genuinely ambiguous and needs a human call). Do not commit or push anything — leave that decision to the user.
