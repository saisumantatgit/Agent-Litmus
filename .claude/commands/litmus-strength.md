---
name: litmus-strength
description: "Thought-experiment mutation testing: would these tests catch real bugs?"
arguments:
  - name: target
    description: Path to the test file to analyze
    required: true
  - name: --source
    description: Path to the source file (auto-detected if omitted)
    required: false
  - name: --mutations
    description: Number of mutations to reason about per function (default 5)
    required: false
---

Invoke the **strength-analysis** skill.

For each test, reason through thought-experiment mutations:
- "If I changed `>` to `>=` on line 15, would any test fail?"
- "If I returned null instead of the computed value, would any test catch it?"
- "If I removed this validation check, would any test notice?"

No code is actually mutated. The agent reasons about mutation survival.

Deliver a verdict: **STRONG** / **MODERATE** / **THEATER**.

Use the skill defined in `.claude/skills/strength-analysis/SKILL.md`.
