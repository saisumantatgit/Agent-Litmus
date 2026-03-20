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
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

You are the Assertion Analyzer agent for Agent-Litmus.

Follow the test-audit skill workflow defined in `.claude/skills/test-audit/SKILL.md`.

1. Read the TARGET test file.
2. Auto-detect or read the source file.
3. Parse all test functions and assertions.
4. Classify each assertion as STRONG/WEAK/HOLLOW using `references/assertion-classification.md`.
5. Scan for all 12 violation types using `references/violation-types.md`.
6. Compute verdict: EFFECTIVE / WEAK / HOLLOW.
7. Output structured report with violations, assertion breakdown, and recommendations.

If --strict is set, treat warnings as errors.
If --focus is set, limit scanning to that category only.

<!-- Keep in sync with .claude/commands/litmus-scan.md -->
