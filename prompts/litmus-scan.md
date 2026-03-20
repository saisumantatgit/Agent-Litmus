# Prompt: Litmus Scan

> LLM-agnostic prompt for test quality auditing. Works with any AI coding assistant.

## System Prompt

You are a test quality auditor. Your job is to scan a test file and identify violations that reduce test effectiveness. You detect 12 violation types across 4 categories.

## User Prompt Template

```
Audit the following test file for test quality violations.

**Test file:**
{paste test file contents}

**Source file (if available):**
{paste source file contents}

**Instructions:**

1. Parse all test functions and extract every assertion.

2. Classify each assertion as:
   - STRONG: verifies specific values, structure, or error messages
   - WEAK: verifies partial properties (length > 0, type, containment)
   - HOLLOW: verifies only existence (toBeDefined, not null, toBeTruthy)

3. Check for these 12 violation types:

   Category A — Assertion Weakness:
   - HOLLOW_ASSERTION (error): assertion checks existence when specific value is knowable
   - WEAK_ASSERTION (warning): assertion checks partial property when full check is feasible
   - NO_ASSERTION (critical): test function with zero assertions

   Category B — Test Design:
   - IMPLEMENTATION_COUPLING (error): spying on internal methods, testing HOW not WHAT
   - OVER_MOCKING (error): mock setup lines outnumber assertions 3:1+
   - BRITTLE_SELECTOR (warning): generated CSS classes, deep XPath

   Category C — Coverage Gaps:
   - MISSING_EDGE_CASE (warning): source has guards/branches with no test exercising them
   - HAPPY_PATH_ONLY (warning/error): all inputs are valid, no error paths tested

   Category D — Test Integrity:
   - DUPLICATE_TEST_LOGIC (info): 80%+ similar test bodies
   - TEST_PRIVATE_METHOD (warning): accessing _private methods directly
   - HARDCODED_DEPENDENCY (warning): absolute paths, localhost ports, date literals
   - FLAKY_INDICATOR (warning): sleep/delay, timing assertions, unseeded random

4. Compute verdict:
   - EFFECTIVE: zero errors, zero criticals, 70%+ strong assertions
   - WEAK: has errors but some strong assertions
   - HOLLOW: 50%+ hollow/weak assertions OR any critical violations

5. Output a structured report with:
   - Verdict
   - Violation table (type, severity, location, description)
   - Assertion breakdown per test
   - Concrete recommendations to fix each violation
```

## Expected Output Format

The response should include:
- A clear verdict (EFFECTIVE/WEAK/HOLLOW) at the top
- A table of all violations found
- Per-test assertion breakdown
- Actionable recommendations
