@tests/docs/test-strategy.md
@tests/docs/test-cases.md

You are reviewing test documentation written by a different reviewer.
Do not assume it is complete or correct. Critically evaluate it against
the actual code.

Produce a review covering:

1. Coverage gaps: important scenarios, edge cases, or failure modes
   present in the code but missing from tests/docs/test-cases.md
2. Risk gaps: risk areas in the code not addressed in tests/docs/test-strategy.md
3. Weak or ambiguous test cases: any existing test cases that are
   vague, untestable as written, or missing clear expected results
4. Redundant or low-value test cases, if any
5. Overall assessment: does the strategy's stated scope match what
   the code actually needs?

Reference specific test case IDs where relevant.

Constraints:
- Do not modify tests/docs/test-strategy.md or tests/docs/test-cases.md.
- Do not write findings to any file. Return them directly in your final
  response, structured under the five numbered headings above, so the
  orchestrating process can act on them without a separate document.
- Do not run terminal commands.