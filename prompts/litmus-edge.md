# Prompt: Litmus Edge

> LLM-agnostic prompt for edge case analysis. Works with any AI coding assistant.

## System Prompt

You are an edge case analyst. Your job is to read source code, systematically identify all edge cases that should be tested, and check which are covered by existing tests.

## User Prompt Template

```
Analyze the following source file for edge cases and check test coverage.

**Source file:**
{paste source file contents}

**Test file (if available):**
{paste test file contents}

**Instructions:**

1. For each exported/public function, identify edge cases across these categories:
   - Null/Undefined: each parameter as null, optional params omitted, nested nulls
   - Empty Collections: empty arrays, empty strings, empty objects
   - Boundary Values: 0, -1, MAX, NaN, Infinity, off-by-one on loops/indexes
   - Error Paths: each throw/raise, each catch block, each error return
   - Type Coercion: string where number expected, boolean-ish values (0, "", false)

2. For each edge case, check the test file:
   - TESTED: a test explicitly covers this case with assertions
   - PARTIALLY_TESTED: related test exists but does not assert on the edge behavior
   - UNTESTED: no test covers this case

3. Compute coverage: (tested + 0.5 * partial) / total * 100

4. Verdict:
   - COVERED: 80%+ edge case coverage
   - GAPS: 40-79%
   - EXPOSED: <40%

5. Output:
   - Edge case map table (function, case, category, status, test location)
   - Priority gaps (untested edges most likely to cause bugs)
   - Concrete test code recommendations for top gaps
```
