---
name: litmus-scan
description: Scan a test file for 12 violation types across assertions, design, coverage, and integrity
arguments:
  - name: target
    description: Path to the test file to audit
    required: true
  - name: --source
    description: Path to the source file under test (auto-detected if omitted)
    required: false
  - name: --strict
    description: Treat warnings as errors for verdict calculation
    required: false
  - name: --focus
    description: "Limit scan to category: A (assertions), B (design), C (coverage), D (integrity)"
    required: false
---

Invoke the **test-audit** skill.

Scan the provided test file for all 12 violation types:

**Category A — Assertion Weakness:** HOLLOW_ASSERTION, WEAK_ASSERTION, NO_ASSERTION
**Category B — Test Design:** IMPLEMENTATION_COUPLING, OVER_MOCKING, BRITTLE_SELECTOR
**Category C — Coverage Gaps:** MISSING_EDGE_CASE, HAPPY_PATH_ONLY
**Category D — Test Integrity:** DUPLICATE_TEST_LOGIC, TEST_PRIVATE_METHOD, HARDCODED_DEPENDENCY

Classify every assertion as STRONG, WEAK, or HOLLOW.

Deliver a verdict: **EFFECTIVE** / **WEAK** / **HOLLOW**.

Use the skill defined in `.claude/skills/test-audit/SKILL.md`.
