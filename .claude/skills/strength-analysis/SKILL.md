# Skill: Strength Analysis

**Command:** `/litmus-strength`
**Agent:** mutation-reasoner
**Allowed Tools:** Read, Glob, Grep, Bash

## Purpose

Thought-experiment mutation testing. For each test, reason about whether meaningful source code changes would be caught. No code is actually mutated — the agent reasons about mutation survival.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| TARGET | Yes | Path to the test file to analyze |
| --source | No | Path to the source file (auto-detected if omitted) |
| --mutations | No | Number of mutations to reason about per function (default: 5) |

## Configuration

If `.litmus-protocol.yaml` exists in the project root, read it and use its values for thresholds, weights, and ignore patterns. Otherwise use defaults defined in this skill.

## Workflow

### Step 1: Resolve Files

1. Read the TARGET test file in full.
2. If --source is provided, read it. Otherwise, auto-detect using naming conventions.
3. Both files are required for this analysis. If source cannot be found, ask the user.

### Step 2: Map Tests to Source Functions

1. For each test in TARGET, identify which source function(s) it exercises.
2. Build a test-to-function map.
3. Identify source functions with zero tests (untested functions).

### Step 3: Generate Thought-Experiment Mutations

For each source function, generate N mutations (default 5) from these categories:

**Operator Mutations:**
- `>` to `>=`, `<` to `<=`, `==` to `!=`
- `+` to `-`, `*` to `/`
- `&&` to `||`, `!` to (removed)

**Value Mutations:**
- Return `null` instead of computed value
- Return empty array instead of populated array
- Off-by-one: `i < length` to `i <= length`
- Swap constant values: `0` to `1`, `true` to `false`

**Logic Mutations:**
- Remove an if-branch entirely
- Swap if/else branches
- Remove a validation check
- Skip a loop iteration (change start index)

**Boundary Mutations:**
- Change boundary from inclusive to exclusive
- Remove boundary check entirely
- Swap min/max values

### Step 4: Reason About Each Mutation

For each mutation, reason through:
1. "If I changed `>` to `>=` on line 15 of the source..."
2. "Which test inputs would hit this line?"
3. "Would the test output change?"
4. "Would any assertion detect the change?"

Classify each mutation as:
- **CAUGHT:** At least one test would fail if this mutation were applied
- **SURVIVED:** No test would detect this change — the mutation survives

### Step 5: Compute Strength Score

- Mutation score = caught / total * 100
- Per-test power rating = mutations caught by this test / mutations applicable to this test

**Verdict:**
- **STRONG:** 80%+ mutations caught — tests are protective
- **MODERATE:** 40-79% caught — tests catch some bugs but miss others
- **THEATER:** <40% caught — tests are green-bar theater, they pass but protect nothing

### Step 6: Output Report

```
## Litmus Strength Analysis: {filename}

**Verdict: {STRONG|MODERATE|THEATER}**
**Source:** {source file}
**Mutation score:** {caught}/{total} ({percentage}%)

### Mutation Results

| # | Source Line | Mutation | Category | Result | Catching Test |
|---|-----------|----------|----------|--------|---------------|
| 1 | line 15: `if (age > 18)` | `>` to `>=` | operator | SURVIVED | — |
| 2 | line 22: `return users.filter(...)` | return `[]` | value | CAUGHT | "should filter active users" |
| 3 | line 30: `if (!email)` | remove check | logic | SURVIVED | — |
| ... |

### Per-Test Power Rating

| Test | Mutations Applicable | Caught | Power |
|------|---------------------|--------|-------|
| "should filter active users" | 4 | 3 | 75% |
| "should create user" | 3 | 1 | 33% |
| ... |

### Surviving Mutations (Most Dangerous)
1. **Line 15:** `if (age > 18)` -> `if (age >= 18)` — no test uses age=18 as boundary input
2. **Line 30:** Removing email validation — no test passes invalid email
3. ...

### Recommendations
- Add boundary test: `expect(isEligible(18)).toBe(false)` to catch operator mutation on line 15
- Add validation test: `expect(() => createUser({email: ''})).toThrow()` to catch line 30 mutation
```
