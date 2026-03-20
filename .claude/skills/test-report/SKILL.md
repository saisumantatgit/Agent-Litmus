# Skill: Test Report

**Command:** `/litmus-report`
**Agent:** quality-aggregator
**Allowed Tools:** Read, Glob, Grep, Bash

## Purpose

Dependency: This skill internally invokes the test-audit skill workflow (Step 2). The test-audit skill must be available.

Batch-audit all test files in a project or scope. Compute a project-wide Test Quality Score (TQS) from 0-100. Rank files, identify patterns, and generate actionable recommendations.

## Configuration

If `.litmus-protocol.yaml` exists in the project root, read it and use its values for thresholds, weights, and ignore patterns. Otherwise use defaults defined in this skill.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| SCOPE | No | Directory or glob pattern (default: current project root) |
| --format | No | Output format: `summary` (default), `full`, `json` |
| --baseline | No | Path to previous report for trend comparison |
| --strict | No | Treat warnings as errors in all scans |

## Workflow

### Step 1: Discover Test Files

1. Search SCOPE for test files using common patterns:
   - `**/*.test.{ts,tsx,js,jsx}`
   - `**/*.spec.{ts,tsx,js,jsx}`
   - `**/test_*.py`
   - `**/*_test.py`
   - `**/*_test.go`
   - `**/*Test.java`
   - `**/tests/**`
   - `**/__tests__/**`
2. Exclude: `node_modules/`, `vendor/`, `.git/`, `dist/`, `build/`
3. Report total test files found.

### Step 2: Batch Scan

For each test file:
1. Run the test-audit skill (internally).
2. Collect: violations, assertion counts (strong/weak/hollow), verdict.
3. Auto-detect source files for edge coverage estimation.

### Step 3: Compute Test Quality Score (TQS)

TQS is a weighted score from 0-100:

```
TQS = assertion_strength * 0.40 + violation_penalty * 0.30 + edge_coverage * 0.30
```

**assertion_strength (0-100):**
- 100 if all assertions are STRONG
- For each WEAK assertion: -1 point per percentage of total
- For each HOLLOW assertion: -2 points per percentage of total
- Formula: 100 - (weak_pct * 1) - (hollow_pct * 2)

**violation_penalty (0-100):**
- Start at 100
- Each critical violation: -15 points
- Each error violation: -8 points
- Each warning: -3 points
- Each info: -1 point
- Floor at 0

**edge_coverage (0-100):**
- Based on edge analysis of source files
- For files without source detection: use assertion_strength as proxy
- For files with source: actual edge coverage percentage

For project-wide TQS: compute per-file TQS scores first, then calculate the weighted average across all files (weighted by number of test assertions per file).

### Step 4: Rank and Categorize

Sort test files by individual TQS:
- **PROTECTED (TQS >= 80):** These tests are doing their job
- **AT_RISK (50-79):** Tests exist but have significant gaps
- **EXPOSED (<50):** Tests are green-bar theater — passing but not protecting

### Step 5: Identify Patterns

Look for project-wide patterns:
- Most common violation type (e.g., "70% of files have HOLLOW_ASSERTION")
- Categories with systemic issues (e.g., "Category C violations in 90% of files")
- Functions/modules with zero test coverage
- Deterioration from baseline (if provided)

### Step 6: Compare to Baseline (if --baseline provided)

- Compare per-file TQS to previous report
- Identify improved files, degraded files, new files
- Compute TQS delta

### Step 7: Output Report

**Summary format (default):**
```
## Litmus Report: {project}

**Project TQS: {score}/100 — {PROTECTED|AT_RISK|EXPOSED}**
**Test files scanned:** {count}
**Total tests:** {count}
**Total assertions:** {strong} strong / {weak} weak / {hollow} hollow

### Score Breakdown
- Assertion Strength: {score}/100 (weight: 40%)
- Violation Penalty: {score}/100 (weight: 30%)
- Edge Coverage: {score}/100 (weight: 30%)

### File Rankings

| Rank | File | TQS | Verdict | Violations | Strong% |
|------|------|-----|---------|------------|---------|
| 1 | auth.test.ts | 92 | PROTECTED | 0E 1W | 95% |
| 2 | user.test.ts | 65 | AT_RISK | 2E 3W | 55% |
| 3 | payment.test.ts | 28 | EXPOSED | 5E 4W | 15% |
| ... |

### Top Violations (Project-wide)
| Violation | Occurrences | Files Affected |
|-----------|-------------|----------------|
| HOLLOW_ASSERTION | 23 | 8/12 |
| MISSING_EDGE_CASE | 18 | 10/12 |
| HAPPY_PATH_ONLY | 12 | 6/12 |
| ... |

### Recommendations (Priority Order)
1. **payment.test.ts** (TQS: 28) — 5 errors, mostly HOLLOW_ASSERTION. Run `/litmus-fix payment.test.ts`
2. **user.test.ts** (TQS: 65) — Missing edge cases for null inputs. Run `/litmus-edge src/user.ts`
3. Project-wide: 70% of files have HOLLOW_ASSERTION — consider team guidelines on assertion specificity

### Trend (if baseline provided)
- Previous TQS: {old} -> Current TQS: {new} ({delta})
- Improved: {files}
- Degraded: {files}
```

**Full format:**
- Includes complete per-file violation details (as if running litmus-scan on each)

**JSON format:**
- Machine-readable output with all scores, violations, and metadata
