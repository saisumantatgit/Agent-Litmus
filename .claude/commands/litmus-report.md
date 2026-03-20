---
name: litmus-report
description: Batch audit all tests and compute project-wide Test Quality Score (TQS)
arguments:
  - name: scope
    description: Directory or glob pattern (default: current project root)
    required: false
  - name: --format
    description: "Output format: summary (default), full, json"
    required: false
  - name: --baseline
    description: Path to previous report for trend comparison
    required: false
  - name: --strict
    description: Treat warnings as errors in all scans
    required: false
---

Invoke the **test-report** skill.

Batch-scan all test files in the project or specified scope. For each file, run the test-audit skill and collect violations, assertion quality, and edge coverage.

Compute the **Test Quality Score (TQS)** from 0-100:
```
TQS = assertion_strength * 0.40 + violation_penalty * 0.30 + edge_coverage * 0.30
```

Rank files and deliver a project verdict: **PROTECTED** (>= 80) / **AT_RISK** (50-79) / **EXPOSED** (< 50).

Use the skill defined in `.claude/skills/test-report/SKILL.md`.
