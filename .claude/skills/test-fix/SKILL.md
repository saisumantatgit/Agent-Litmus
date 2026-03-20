# Skill: Test Fix

**Command:** `/litmus-fix`
**Agent:** test-improver
**Allowed Tools:** Read, Glob, Grep, Bash, Edit, Write

## Purpose

Takes violations from a litmus-scan audit and generates concrete improved test code. Does NOT generate test files from scratch — improves existing weak tests.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| TARGET | Yes | Path to the test file to improve |
| --source | No | Path to the source file (auto-detected if omitted) |
| --audit-report | No | Previous litmus-scan output to use as input (otherwise runs a fresh scan) |
| --auto | No | Apply fixes automatically without confirmation |
| --focus | No | Fix only a specific violation type or category: A, B, C, D, or a type like HOLLOW_ASSERTION |

## Configuration

If `.litmus-protocol.yaml` exists in the project root, read it and use its values for thresholds, weights, and ignore patterns. Otherwise use defaults defined in this skill.

## Workflow

### Step 1: Gather Context

1. Read the TARGET test file.
2. Read the source file (provided or auto-detected).
3. If --audit-report is provided, parse violations from it. Otherwise, run the test-audit skill internally to get violations.

### Step 2: Prioritize Fixes

Order violations by impact:
1. **Critical first:** NO_ASSERTION — tests with no assertions
2. **Errors next:** HOLLOW_ASSERTION, IMPLEMENTATION_COUPLING, OVER_MOCKING
3. **Warnings:** WEAK_ASSERTION, MISSING_EDGE_CASE, HAPPY_PATH_ONLY
4. **Info last:** DUPLICATE_TEST_LOGIC

If --focus is provided, filter to only that category or type.

### Step 3: Generate Fixes

For each violation, generate a concrete fix:

**HOLLOW_ASSERTION -> STRONG_ASSERTION:**
```
// Before (HOLLOW)
expect(result).toBeDefined();

// After (STRONG)
expect(result.name).toBe('Alice');
expect(result.email).toBe('alice@example.com');
expect(result.createdAt).toBeInstanceOf(Date);
```

**WEAK_ASSERTION -> SPECIFIC_ASSERTION:**
```
// Before (WEAK)
expect(result.length).toBeGreaterThan(0);

// After (STRONG)
expect(result).toEqual([
  { id: 1, name: 'Alice', active: true },
  { id: 2, name: 'Bob', active: true },
]);
```

**NO_ASSERTION -> ADD_ASSERTIONS:**
```
// Before (no assertions)
test('should process data', () => {
  processData(input);
});

// After
test('should process data', () => {
  const result = processData(input);
  expect(result.status).toBe('processed');
  expect(result.items).toHaveLength(3);
  expect(result.errors).toEqual([]);
});
```

**MISSING_EDGE_CASE -> NEW_TEST:**
```
// New test added
test('should handle null input', () => {
  expect(() => createUser(null)).toThrow('Name is required');
});

test('should handle empty string', () => {
  expect(() => createUser({ name: '' })).toThrow('Name cannot be empty');
});
```

**IMPLEMENTATION_COUPLING -> BEHAVIOR_TEST:**
```
// Before (coupled to implementation)
test('should call validator', () => {
  const spy = jest.spyOn(service, '_validate');
  service.process(data);
  expect(spy).toHaveBeenCalled();
});

// After (tests behavior)
test('should reject invalid data', () => {
  expect(() => service.process(invalidData)).toThrow('Validation failed');
});
```

**OVER_MOCKING -> REDUCED_MOCKING:**
- Identify which mocks are essential vs which are testing implementation
- Replace mocks with real implementations where feasible
- Use integration-style tests for heavily-mocked units

### Step 4: Present or Apply

If --auto is NOT set:
- Present each fix with before/after comparison
- Explain why the fix improves test quality
- Wait for user confirmation

If --auto IS set:
- Apply all fixes using the Edit tool
- Report what was changed

### Step 5: Output Report

```
## Litmus Fix: {filename}

**Violations addressed:** {count}
**Fixes generated:** {count}
**Applied:** {yes/no}

### Fixes

#### Fix 1: HOLLOW_ASSERTION at line 15
**Before:**
expect(result).toBeDefined();

**After:**
expect(result.name).toBe('Alice');
expect(result.email).toBe('alice@example.com');

**Why:** The source function `createUser` returns a User object with known fields. Checking `.toBeDefined()` would pass even if the function returned `{ garbage: true }`.

#### Fix 2: MISSING_EDGE_CASE — null input
**New test added after line 30:**
test('should reject null input', () => {
  expect(() => createUser(null)).toThrow('Name is required');
});

**Why:** Source line 5 has `if (!name) throw new Error('Name is required')` but no test exercises this path.

### Post-Fix Assessment
- **Before:** WEAK (3 errors, 2 warnings)
- **After:** EFFECTIVE (0 errors, 1 warning)
- **Assertion quality:** 40% strong -> 85% strong
```
