# qa-toolkit-skills

Claude Code plugin(s) for QA workflows. Hosts two skills:

- **`qa-orientation`** — a read-only briefing for a QA engineer new to a
  project: what the app is, its tech stack, test stack, existing QA
  coverage, and how it's deployed/CI'd.
- **`qa-pipeline`** — chains QA documentation and Playwright test
  automation into one flow: plan → independent review → fold findings back
  into the plan → generate and verify automation for whatever changed.

`qa-pipeline` doesn't just review test docs and stop — the review's
findings get acted on in the same pass, so nothing sits unresolved.

## qa-orientation

### What it does

Running `/qa-orientation` explores the repo, narrates a briefing, and
saves it as a dated snapshot to `tests/docs/qa-orientation.md` — the
only file it touches; each run overwrites it wholesale. It covers:

- **What the app is** — purpose, problem it solves, who it's for.
- **Tech stack** — language, framework(s), major libraries.
- **Test stack and conventions** — reads `AGENTS.md` if present, and
  the test runner config. It also writes a structured fields block
  (base URL, test command, folder structure, selector strategy, naming)
  into the saved snapshot, falling back to discovered facts or sane
  toolkit defaults when `AGENTS.md` doesn't exist — this is what
  `qa-pipeline` falls back to when a project has no `AGENTS.md`.
- **Existing QA coverage** — summarizes `tests/docs/test-strategy.md` /
  `test-cases.md` if present, and flags if they don't exist yet.
- **Deployment and CI/CD** — what's found in `.github/workflows`,
  `Dockerfile`, or similar, and whether tests gate merges/deploys.
- **How to run it locally** — the actual dev-server and test commands.

Use it before touching an unfamiliar project, or whenever you want a
refresher on how the pieces fit together.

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
- Conventions to adapt to (base URL, folder structure, selector
  strategy) — **optional**: from `AGENTS.md` at the project root if you
  have one, or the skill runs `qa-orientation` itself first to derive
  them if you don't. No manual setup is strictly required. If you do
  want to declare real conventions instead of accepting the derived
  defaults, copy [`templates/AGENTS.md.example`](templates/AGENTS.md.example)
  into the project root as a starting point — see [`templates/`](templates/).
- If the project has no `tests/docs/test-cases.md` yet, the skill
  bootstraps both docs from scratch on first run.

### Design notes

- **Base URL and dev-server start command are never hardcoded** in the
  skill — they're read from the target project's `AGENTS.md` /
  `package.json` each run, so the same skill works unmodified across
  projects on different ports/scripts.
- **AGENTS.md isn't a hard requirement.** `qa-pipeline` reads it if
  present; otherwise it falls back to the structured fields
  `qa-orientation` derives (running that skill first to generate them
  if neither file exists yet). `AGENTS.md` stays the authoritative
  source when a team has actually written one — the fallback only
  fills the gap, it doesn't override a real decision.
