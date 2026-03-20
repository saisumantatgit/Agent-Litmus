# Skill: Edge Analysis

**Command:** `/litmus-edge`
**Agent:** edge-detector
**Allowed Tools:** Read, Glob, Grep, Bash

## Purpose

Given a SOURCE file, identify all edge cases that should be tested and check which ones are actually covered by existing tests.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| SOURCE | Yes | Path to the source file to analyze |
| --test | No | Path to the test file (auto-detected if omitted) |
| --depth | No | Analysis depth: `basic` (default) or `thorough` |

## Configuration

If `.litmus-protocol.yaml` exists in the project root, read it and use its values for thresholds, weights, and ignore patterns. Otherwise use defaults defined in this skill.

## Workflow

### Step 1: Resolve Files

1. Read the SOURCE file in full.
2. If --test is provided, read that file. Otherwise, auto-detect:
   - `foo.ts` -> `foo.test.ts`, `foo.spec.ts`, `__tests__/foo.ts`
   - `foo.py` -> `test_foo.py`, `tests/test_foo.py`
   - `foo.go` -> `foo_test.go`
   - `Foo.java` -> `FooTest.java`, `FooTests.java`
3. If no test file found, note it — analysis will show all edges as UNTESTED.

### Step 2: Extract Functions and Parameters

1. Identify all exported/public functions, methods, and classes.
2. For each function, extract:
   - Parameters and their types (explicit or inferred)
   - Return types
   - Internal branches (if/else, switch, try/catch, ternary)
   - Guard clauses and validation checks
   - External calls and dependencies

### Step 3: Enumerate Edge Cases

For each function, systematically identify edge cases across these categories:

**Null/Undefined:**
- Each parameter passed as null, undefined, or None
- Optional parameters omitted entirely
- Nested properties that could be undefined

**Empty Collections:**
- Empty arrays, empty strings, empty objects, empty maps
- Collections with exactly one element (boundary)

**Boundary Values:**
- Zero, negative numbers, MAX_SAFE_INTEGER, Infinity, NaN
- Empty string vs whitespace-only string
- Off-by-one: array index at length, loop bounds
- Min/max of documented ranges

**Error Paths:**
- Every try/catch block — what triggers the catch?
- Every thrown error — is it tested?
- Network failures, file not found, permission denied
- Invalid input that should be rejected

**Type Coercion (dynamic languages):**
- String where number expected, number where string expected
- Boolean-ish values: 0, "", false, null
- Array where single value expected

**State Transitions (if --depth thorough):**
- Multiple calls in sequence — does state accumulate correctly?
- Concurrent access — race conditions
- Re-initialization after error state

### Step 4: Cross-Reference Against Tests

For each identified edge case:
1. Search the test file for test inputs matching the edge case.
2. Classify as:
   - **TESTED:** A test explicitly covers this edge case with assertions
   - **PARTIALLY_TESTED:** Related test exists but does not assert on the edge behavior
   - **UNTESTED:** No test covers this edge case

### Step 5: Compute Verdict

- Count: total edge cases, tested, partially tested, untested
- Coverage percentage = (tested + 0.5 * partially_tested) / total * 100

**Verdict:**
- **COVERED:** 80%+ edge case coverage
- **GAPS:** 40-79% coverage
- **EXPOSED:** <40% coverage

### Step 6: Output Report

```
## Litmus Edge Analysis: {filename}

**Verdict: {COVERED|GAPS|EXPOSED}**
**Source:** {source file}
**Test:** {test file or "not detected"}
**Edge cases found:** {total}
**Coverage:** {tested}/{total} ({percentage}%)

### Edge Case Map

| # | Function | Edge Case | Category | Status | Test Location |
|---|----------|-----------|----------|--------|---------------|
| 1 | createUser | name is null | null/undefined | UNTESTED | — |
| 2 | createUser | name is empty string | empty | TESTED | line 45 |
| 3 | createUser | email format invalid | error path | UNTESTED | — |
| ... |

### Priority Gaps (Untested edges most likely to cause bugs)
1. `createUser(null)` — no null guard in source, will throw TypeError at runtime
2. `processPayment(0)` — zero amount not validated, may create empty transaction
3. ...

### Recommendations
- Add test: `expect(() => createUser(null)).toThrow('Name is required')`
- Add test: `expect(processPayment(0)).rejects.toMatch('Invalid amount')`
- ...
```
