---
name: litmus-edge
description: Identify all edge cases in source code and check which are tested
arguments:
  - name: source
    description: Path to the source file to analyze
    required: true
  - name: --test
    description: Path to the test file (auto-detected if omitted)
    required: false
  - name: --depth
    description: "Analysis depth: basic (default) or thorough"
    required: false
---

Invoke the **edge-analysis** skill.

Analyze the source file to enumerate all edge cases across categories:
- Null/undefined inputs
- Empty collections
- Boundary values
- Error paths
- Type coercion (dynamic languages)
- State transitions (if --depth thorough)

Cross-reference against the test file to classify each edge case as TESTED, PARTIALLY_TESTED, or UNTESTED.

Deliver a verdict: **COVERED** / **GAPS** / **EXPOSED**.

Use the skill defined in `.claude/skills/edge-analysis/SKILL.md`.
