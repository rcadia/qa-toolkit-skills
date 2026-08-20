Act as a senior QA engineer. Review this code and generate:

1. A test strategy document covering:
   - Scope: what's in and out of scope for this testing effort
   - Risk areas: which parts of this code are highest-risk and why
   - Test types needed (unit, integration, API, E2E, etc.) and where each applies
   - Assumptions and dependencies

2. A prioritized list of test cases covering positive, negative, and edge cases.
   For each test case include:
   - ID
   - Title
   - Priority (High/Medium/Low)
   - Preconditions
   - Steps
   - Expected result

3. A short section flagging any code paths or edge cases you notice
   that appear untested or under-tested in the existing codebase.

Constraints:
- Do not modify, create, or delete any existing files.
- Only create two new files: tests/docs/test-strategy.md and tests/docs/test-cases.md
- Do not run any terminal commands.