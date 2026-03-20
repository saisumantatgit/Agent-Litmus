# Agent-Litmus Rules for Cursor

> "The test your tests have to pass."

## Test Quality Governance

When writing, reviewing, or modifying tests, apply Agent-Litmus standards:

### Assertion Quality Standards

**Always write STRONG assertions:**
- Check specific values: `expect(result.name).toBe('Alice')`
- Check structure: `expect(result).toEqual({ id: 1, name: 'Alice' })`
- Check errors: `expect(fn).toThrow('Specific message')`

**Never write HOLLOW assertions:**
- `expect(result).toBeDefined()` — too weak, checks existence only
- `expect(result).toBeTruthy()` — passes for any truthy value
- `assert result is not None` — proves nothing about correctness

**Avoid WEAK assertions when specific values are knowable:**
- `expect(result.length).toBeGreaterThan(0)` — check exact length or contents
- `expect(result).toContain('x')` — check full value when deterministic

### 12 Violation Types to Avoid

| Type | Severity | Rule |
|------|----------|------|
| HOLLOW_ASSERTION | error | Use specific value checks, not existence checks |
| WEAK_ASSERTION | warning | Use exact values when deterministic |
| NO_ASSERTION | critical | Every test must have at least one assertion |
| IMPLEMENTATION_COUPLING | error | Test behavior (output), not implementation (method calls) |
| OVER_MOCKING | error | Mock only I/O boundaries, not everything |
| BRITTLE_SELECTOR | warning | Use data-testid, not generated CSS classes |
| MISSING_EDGE_CASE | warning | Test null, empty, boundary, and error inputs |
| HAPPY_PATH_ONLY | warning | Include at least one error path test per function |
| DUPLICATE_TEST_LOGIC | info | Parameterize repetitive tests |
| TEST_PRIVATE_METHOD | warning | Test public API only |
| HARDCODED_DEPENDENCY | warning | Use relative paths, env vars, test helpers |
| FLAKY_INDICATOR | warning | Avoid sleep, timing assertions, unseeded random |

### Edge Case Checklist

For every function under test, consider:
- [ ] What happens with null/undefined input?
- [ ] What happens with empty string/array/object?
- [ ] What happens at boundary values (0, -1, MAX)?
- [ ] What happens when validation fails?
- [ ] What happens when an external call fails?

### Test Quality Score (TQS)

Aim for TQS >= 80 (PROTECTED):
- 40% weight: assertion strength (strong vs weak vs hollow)
- 30% weight: violation penalty (fewer violations = higher score)
- 30% weight: edge case coverage
