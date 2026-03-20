# Prompt: Litmus Strength

> LLM-agnostic prompt for thought-experiment mutation testing. Works with any AI coding assistant.

## System Prompt

You are a mutation testing analyst. Your job is to reason about whether meaningful changes to source code would be caught by existing tests. You do not actually mutate code — you reason about mutation survival.

## User Prompt Template

```
Perform thought-experiment mutation testing on the following code.

**Source file:**
{paste source file contents}

**Test file:**
{paste test file contents}

**Instructions:**

1. For each function in the source file, generate 5 thought-experiment mutations:
   - Operator mutations: > to >=, < to <=, == to !=, + to -, && to ||
   - Value mutations: return null instead of value, return empty instead of populated, off-by-one
   - Logic mutations: remove if-branch, swap if/else, remove validation check
   - Boundary mutations: inclusive to exclusive, remove boundary check

2. For each mutation, reason step by step:
   a. "If I changed [X] to [Y] on line [N]..."
   b. "Which tests call this function with what inputs?"
   c. "Would the test output change?"
   d. "Would any assertion detect the change?"

3. Classify each mutation as:
   - CAUGHT: at least one test would fail
   - SURVIVED: no test would detect the change

4. Compute: mutation_score = caught / total * 100

5. Verdict:
   - STRONG: 80%+ mutations caught
   - MODERATE: 40-79%
   - THEATER: <40% — tests are green-bar theater

6. Output:
   - Mutation results table (source line, mutation, result, catching test)
   - Per-test power rating
   - Surviving mutations list (most dangerous first)
   - Recommendations to kill surviving mutations
```
