# Skill: Test Audit

**Command:** `/litmus-scan`
**Agent:** assertion-analyzer
**Allowed Tools:** Read, Glob, Grep, Bash

## Purpose

Scan a single test file for all 12 violation types across 4 categories. Determine whether the tests are EFFECTIVE, WEAK, or HOLLOW.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| TARGET | Yes | Path to the test file to audit |
| --source | No | Path to the source file under test (auto-detected if omitted) |
| --strict | No | Treat warnings as errors for verdict calculation |
| --focus | No | Limit scan to a specific category: A (assertions), B (design), C (coverage), D (integrity) |

## Configuration

If `.litmus-protocol.yaml` exists in the project root, read it and use its values for thresholds, weights, and ignore patterns. Otherwise use defaults defined in this skill.

## Workflow

### Step 1: Resolve Files

1. Read the TARGET test file in full.
2. If --source is provided, read that file. Otherwise, auto-detect:
   - `foo.test.ts` -> `foo.ts`
   - `test_foo.py` -> `foo.py`
   - `foo_test.go` -> `foo.go`
   - `FooTest.java` -> `Foo.java`
   - Search in `src/`, `lib/`, `app/`, parent directories.
3. If no source file found, note it and proceed (coverage analysis will be limited).

### Step 2: Parse Test Structure

1. Identify the test framework (Jest, Pytest, Go testing, JUnit, Mocha, Vitest, etc.).
2. Extract all test functions/blocks (`it()`, `test()`, `def test_`, `func Test`, `@Test`).
3. For each test, extract all assertions.
4. Map assertions to the source behaviors they validate.

### Step 3: Scan for Violations — Category A (Assertion Weakness)

**HOLLOW_ASSERTION** (error):
- `expect(x).toBeDefined()` / `expect(x).toBeTruthy()` when specific value is knowable
- `assert x is not None` when x should be a specific value
- `assertNotNull(result)` when result has verifiable properties
- Detection: assertion checks existence/truthiness but source function returns concrete values

**WEAK_ASSERTION** (warning):
- `expect(result.length).toBeGreaterThan(0)` — confirms non-empty but not correct data
- `assert len(result) > 0` — same pattern
- `expect(result).toContain(x)` when full result is deterministic
- Detection: assertion checks partial property when full verification is feasible

**NO_ASSERTION** (critical):
- Test function body has zero assertion calls
- Test calls source function but never checks return value
- Detection: parse test body, count assertion statements — if zero, flag

### Step 4: Scan for Violations — Category B (Test Design)

**IMPLEMENTATION_COUPLING** (error):
- `jest.spyOn(service, '_internalMethod')`
- Testing private method calls rather than public behavior
- Mocking the thing you are testing
- Detection: spy/mock targets match the module under test's internal methods

**OVER_MOCKING** (error):
- More mock setup lines than assertion lines
- Every dependency mocked — test is a tautology proving mocks return what you told them to
- Detection: count mock/stub/spy setup vs assertion lines; ratio > 3:1 flags

**BRITTLE_SELECTOR** (warning):
- CSS selectors on generated classes: `.css-1a2b3c`, `.MuiButton-root`
- XPath by absolute DOM depth: `/html/body/div[3]/span`
- Snapshot matching on volatile output
- Detection: regex for generated class patterns, deep XPath, large snapshot blocks

### Step 5: Scan for Violations — Category C (Coverage Gaps)

**MISSING_EDGE_CASE** (warning):
- Source has null checks but no test passes null
- Source has array operations but no test passes empty array
- Source has numeric comparisons but no test uses boundary values (0, -1, MAX)
- Source throws errors but no test expects thrown errors
- Detection: cross-reference source branches/guards with test inputs

**HAPPY_PATH_ONLY** (warning, escalates to error if source has error handling):
- All test inputs are valid, well-formed, typical values
- Source has try/catch, if/else error paths, validation — none tested
- Detection: all test inputs are "normal"; source has error-handling code paths

### Step 6: Scan for Violations — Category D (Test Integrity)

**DUPLICATE_TEST_LOGIC** (info):
- Two or more tests with identical assertion patterns, differing only in trivial input
- Same code path tested 3+ times with `1, 2, 3` as inputs
- Detection: AST/text similarity between test bodies > 80%

**TEST_PRIVATE_METHOD** (warning):
- Direct access to `_privateMethod`, `__internal`, or non-exported functions
- Using reflection/hacks to access private members
- Detection: regex for underscore-prefixed method access, reflection APIs

**HARDCODED_DEPENDENCY** (warning):
- Absolute file paths: `/Users/dev/project/data.json`
- Hardcoded ports: `localhost:3000`, `127.0.0.1:8080`
- Date literals: `new Date('2024-01-15')`, frozen timestamps
- Detection: regex for path patterns, localhost/IP+port, date constructors with literals

**FLAKY_INDICATOR** (warning):
- `setTimeout`, `sleep`, timing-based assertions
- `Math.random()`, unseeded random values
- Non-deterministic ordering assumptions
- Detection: regex for sleep/setTimeout/random calls, timing assertions

### Step 7: Compute Verdict

Count violations by severity:
- **Critical:** NO_ASSERTION
- **Error:** HOLLOW_ASSERTION, IMPLEMENTATION_COUPLING, OVER_MOCKING
- **Warning:** WEAK_ASSERTION, BRITTLE_SELECTOR, MISSING_EDGE_CASE, HAPPY_PATH_ONLY (escalates to error if source code has error handling that tests don't cover), TEST_PRIVATE_METHOD, HARDCODED_DEPENDENCY, FLAKY_INDICATOR
- **Info:** DUPLICATE_TEST_LOGIC

If --strict: warnings count as errors.

Classify assertions:
- **STRONG:** Checks specific values, structure, error messages, or state transitions
- **WEAK:** Checks partial properties (length > 0, contains, type checks)
- **HOLLOW:** Checks existence only (toBeDefined, toBeTruthy, not None)

**Verdict:**
- **EFFECTIVE:** Zero errors, zero criticals, 70%+ of assertions are STRONG
- **WEAK:** Has errors but some STRONG assertions exist
- **HOLLOW:** 50%+ of assertions are HOLLOW/WEAK, OR any critical violations

### Step 8: Output Report

```
## Litmus Scan: {filename}

**Verdict: {EFFECTIVE|WEAK|HOLLOW}**
**Source:** {source file or "not detected"}
**Framework:** {detected framework}
**Tests found:** {count}
**Assertions:** {strong}/{weak}/{hollow} (total: {n})

### Violations Found

| # | Type | Severity | Location | Description |
|---|------|----------|----------|-------------|
| 1 | HOLLOW_ASSERTION | error | line 15 | expect(result).toBeDefined() — result is a User object with verifiable fields |
| ... |

### Assertion Breakdown

| Test | Assertions | Strong | Weak | Hollow | Rating |
|------|-----------|--------|------|--------|--------|
| "should create user" | 3 | 1 | 1 | 1 | WEAK |
| ... |

### Recommendations
- Replace `expect(result).toBeDefined()` with `expect(result.name).toBe('Alice')`
- Add error path test: what happens when input is null?
- ...
```
