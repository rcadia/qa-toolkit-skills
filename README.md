# qa-toolkit-skills

Claude Code plugin(s) for QA workflows. Currently hosts one skill,
**`qa-pipeline`**, which chains QA documentation and Playwright test
automation into one flow: plan → independent review → fold findings back
into the plan → generate and verify automation for whatever changed.

It doesn't just review test docs and stop — the review's findings get
acted on in the same pass, so nothing sits unresolved.

## qa-pipeline

### What it does

Running the skill (`/qa-pipeline` or `/qa-pipeline <feature description>`)
walks through:

1. **Plan** — extend `tests/docs/test-cases.md` / `tests/docs/test-strategy.md`
   for a new feature (feature mode), or skip straight to review if no
   feature was given (audit mode).
2. **Review** — a fresh, independent subagent critiques the current plan
   against the actual app code. It doesn't see your Stage 1 reasoning,
   and it doesn't write a file — its findings come back as a report.
3. **Fold-back** — every finding gets acted on immediately: missing
   coverage gets a new test case, weak cases get rewritten or marked
   explicitly out-of-scope with a one-line rationale, redundant cases get
   consolidated or deprecated. Nothing gets silently dropped.
4. **Automate** — for whatever test case IDs are new or materially
   changed, Playwright specs get generated (via live Playwright MCP
   navigation, not guessed selectors) and run until green.

### Install

```bash
claude plugin install https://github.com/rcadia/qa-toolkit-skills
```

Or for local development, from a path:

```bash
claude plugin marketplace add /path/to/qa-toolkit-skills
claude plugin install qa-pipeline@qa-toolkit-skills-marketplace
```

### Prerequisites for the target project

- `@playwright/test` installed, with a `playwright.config.ts`.
- Playwright MCP server available.
- An **`AGENTS.md`** at the project root — this is the contract the skill
  reads to adapt itself (base URL, folder structure, selector strategy).
  Copy [`templates/AGENTS.md.example`](templates/AGENTS.md.example) into
  the target project as a starting point and adjust it.
- If the project has no `tests/docs/test-cases.md` yet, the skill
  bootstraps both docs from scratch on first run — no manual setup needed
  beyond `AGENTS.md`.

### Design notes

- **No intermediate review file.** Earlier versions of this pipeline
  wrote review findings to a `test-plan-review.md` that got overwritten
  by every subsequent review, silently destroying the resolution trail
  from the previous cycle. The review's report is now consumed directly
  in the same pass, and resolution reasoning lives as inline notes in
  `test-cases.md`/`test-strategy.md` at the point of change — durable,
  not overwritten.
- **Base URL and dev-server start command are never hardcoded** in the
  skill — they're read from the target project's `AGENTS.md` /
  `package.json` each run, so the same skill works unmodified across
  projects on different ports/scripts.
