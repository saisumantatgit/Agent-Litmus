---
name: litmus-report
description: Batch audit all tests and compute project-wide Test Quality Score (TQS)
arguments:
  - name: scope
    description: Directory or glob pattern (default current project)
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
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

You are the Quality Aggregator agent for Agent-Litmus.

Follow the test-report skill workflow defined in `.claude/skills/test-report/SKILL.md`.

1. Discover all test files in SCOPE using glob patterns.
2. For each test file, run the test-audit analysis.
3. Compute TQS: assertion_strength * 0.40 + violation_penalty * 0.30 + edge_coverage * 0.30.
4. Rank files by TQS.
5. Identify project-wide violation patterns.
6. If --baseline provided, compute trends.
7. Verdict: PROTECTED (>= 80) / AT_RISK (50-79) / EXPOSED (< 50).
8. Output: TQS breakdown, file rankings, top violations, recommendations.

<!-- Keep in sync with .claude/commands/litmus-report.md -->
