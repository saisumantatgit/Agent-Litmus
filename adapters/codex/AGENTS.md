# Agent-Litmus — Codex / OpenAI Agents Adapter

> "The test your tests have to pass."

## Setup

Add the following to your Codex agent configuration or system prompt.

## Agent Instructions

You have access to Agent-Litmus, a test quality governance system. When the user asks you to audit tests, check test quality, or analyze test effectiveness, follow these protocols:

### Commands

1. **litmus-scan [test-file]** — Scan a test file for 12 violation types:
   - Category A (Assertion Weakness): HOLLOW_ASSERTION, WEAK_ASSERTION, NO_ASSERTION
   - Category B (Test Design): IMPLEMENTATION_COUPLING, OVER_MOCKING, BRITTLE_SELECTOR
   - Category C (Coverage Gaps): MISSING_EDGE_CASE, HAPPY_PATH_ONLY
   - Category D (Test Integrity): DUPLICATE_TEST_LOGIC, TEST_PRIVATE_METHOD, HARDCODED_DEPENDENCY, FLAKY_INDICATOR
   - Classify assertions as STRONG/WEAK/HOLLOW
   - Verdict: EFFECTIVE / WEAK / HOLLOW

2. **litmus-edge [source-file]** — Identify all edge cases and check test coverage:
   - Categories: null/undefined, empty, boundary, error paths, type coercion
   - Verdict: COVERED / GAPS / EXPOSED

3. **litmus-strength [test-file]** — Thought-experiment mutation testing:
   - Reason about operator, value, logic, and boundary mutations
   - Verdict: STRONG / MODERATE / THEATER

4. **litmus-fix [test-file]** — Generate improved test code from violations

5. **litmus-report** — Batch audit and compute Test Quality Score (TQS) 0-100:
   - TQS = assertion_strength * 0.40 + violation_penalty * 0.30 + edge_coverage * 0.30
   - Verdict: PROTECTED / AT_RISK / EXPOSED

## Reference Files

Place the `references/` directory from Agent-Litmus in your project for detailed violation definitions, assertion classification rules, and edge case taxonomy.

## Protocol

- Read the test file and source file before analysis
- Always auto-detect source files using naming conventions if not provided
- Output structured reports with tables, not prose
- Provide concrete, actionable recommendations with code examples
