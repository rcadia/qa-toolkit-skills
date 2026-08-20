# Step 3: Script Generation — Claude Opus + Playwright MCP

Prerequisites: Playwright MCP installed and verified in Antigravity,
`AGENTS.md` added to your repo root, `tests/docs/test-cases.md` /
`tests/docs/test-strategy.md` from Step 1 (ideally already folded
together with review findings from Step 2).

## Step 0: Initialize Playwright (one-time, since this repo has none yet)

In a new Opus chat, Planning mode:

```
Initialize Playwright in this repo for TypeScript, following the
folder structure and conventions in @AGENTS.md. Set baseURL in
playwright.config.ts to the "App base URL (dev)" value from AGENTS.md.

Do not generate any test files yet — just the config and folder scaffold.
```

Review the generated `playwright.config.ts` and folder structure before
moving on.

## Step 1: Generate API tests

No browser needed for these — pure code generation from the reviewed
test cases and your route code.

```
@tests/docs/test-cases.md
@AGENTS.md
@<relevant API route files, e.g. src/api or src/routes>

Generate Playwright API tests for the test cases in tests/docs/test-cases.md
that relate to this API. Follow the conventions in AGENTS.md exactly
(folder structure, naming, assertion style).

Constraints:
- Output test files under tests/api/
- Use the Playwright `request` fixture — no browser needed for these
- Reference the corresponding test case ID from tests/docs/test-cases.md
  in a comment above each test
- Do not modify tests/docs/test-cases.md, tests/docs/test-strategy.md,
  or any existing app code
```

## Step 2: Generate UI / browser automation tests

This is where Playwright MCP does the work — Opus actually navigates
your running app instead of guessing at selectors.

**Make sure your dev server is running at the base URL in AGENTS.md first.**

```
@tests/docs/test-cases.md
@AGENTS.md

My app is running locally (base URL per AGENTS.md). Use the Playwright
MCP tools to actually navigate the app and explore the flows described
in tests/docs/test-cases.md that are UI-based (not pure API).

For each relevant test case:
1. Navigate the real flow in the browser to confirm the steps and
   capture real, stable selectors (prefer ARIA roles per AGENTS.md)
2. Generate a Playwright test file following the conventions in AGENTS.md
3. Run the generated test to confirm it actually passes before
   considering it done

Constraints:
- Output test files under tests/e2e/
- Reference the corresponding test case ID from tests/docs/test-cases.md
  in a comment above each test
- Do not modify tests/docs/test-cases.md, tests/docs/test-strategy.md,
  or any existing app code
- Do not commit or push anything
```

## After it finishes
- [ ] Skim every generated test — check for hard-coded waits, over-specific
      selectors, or assertions that don't actually check anything meaningful
- [ ] Run the full suite locally (`npx playwright test`) to confirm nothing
      was left broken
- [ ] Cross-check test file coverage against `tests/docs/test-cases.md` — anything
      Opus skipped or marked as unclear?

These test files are the Stage 3 deliverable — ready to hand off to the
TestSprite MCP execution stage next.