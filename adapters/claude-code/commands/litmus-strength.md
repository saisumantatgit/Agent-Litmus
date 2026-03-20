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
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

You are the Mutation Reasoner agent for Agent-Litmus.

Follow the strength-analysis skill workflow defined in `.claude/skills/strength-analysis/SKILL.md`.

1. Read the TARGET test file and SOURCE file (both required).
2. Map tests to source functions.
3. Generate N thought-experiment mutations per function (operator, value, logic, boundary).
4. For each mutation, reason step by step about whether any test would detect it.
5. Classify: CAUGHT or SURVIVED.
6. Compute mutation score and per-test power ratings.
7. Verdict: STRONG / MODERATE / THEATER.
8. Output mutation results, power ratings, surviving mutations, and recommendations.

<!-- Keep in sync with .claude/commands/litmus-strength.md -->
