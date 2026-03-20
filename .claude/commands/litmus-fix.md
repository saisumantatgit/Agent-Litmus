---
name: litmus-fix
description: Generate concrete improved test code from violation findings
arguments:
  - name: target
    description: Path to the test file to improve
    required: true
  - name: --source
    description: Path to the source file (auto-detected if omitted)
    required: false
  - name: --audit-report
    description: Previous litmus-scan output to use as input
    required: false
  - name: --auto
    description: Apply fixes automatically without confirmation
    required: false
  - name: --focus
    description: "Fix only a specific violation type or category: A, B, C, D, or HOLLOW_ASSERTION etc."
    required: false
---

Invoke the **test-fix** skill.

Take violations from a litmus-scan audit (or run a fresh scan) and generate concrete improved test code:
- Replace HOLLOW assertions with STRONG assertions
- Replace WEAK assertions with specific value checks
- Add assertions to NO_ASSERTION tests
- Add new edge case tests for MISSING_EDGE_CASE violations
- Refactor IMPLEMENTATION_COUPLING into behavior tests
- Reduce OVER_MOCKING to essential mocks only

Does NOT generate test files from scratch — improves existing weak tests.

Use the skill defined in `.claude/skills/test-fix/SKILL.md`.
