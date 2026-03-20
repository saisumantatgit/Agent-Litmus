# Violation Types Reference

Agent-Litmus detects 12 violation types across 4 categories. Each violation indicates a specific way that tests fail to protect the code they claim to cover.

---

## Category A: Assertion Weakness

### 1. HOLLOW_ASSERTION

| Field | Value |
|-------|-------|
| **Severity** | error |
| **Category** | A — Assertion Weakness |
| **Detection** | Assertion checks existence/truthiness when specific value is knowable |

**Definition:** An assertion that verifies only that a value exists, not that the value is correct. It passes for almost any non-null result, providing near-zero regression protection.

**Examples:**
```javascript
// JavaScript/Jest
expect(result).toBeDefined();
expect(result).toBeTruthy();
expect(result).not.toBeNull();
```
```python
# Python/Pytest
assert result is not None
assert result
assert bool(result)
```
```go
// Go
if result == nil { t.Fatal("result is nil") }
```
```java
// Java/JUnit
assertNotNull(result);
assertTrue(result != null);
```

**Why It Matters:** If `createUser("Alice")` is supposed to return `{ name: "Alice", id: 1 }` but instead returns `{ error: true }`, a hollow assertion like `expect(result).toBeDefined()` still passes. The test is green. The code is broken.

---

### 2. WEAK_ASSERTION

| Field | Value |
|-------|-------|
| **Severity** | warning |
| **Category** | A — Assertion Weakness |
| **Detection** | Assertion checks partial property when full verification is feasible |

**Definition:** An assertion that verifies a partial property of the result (length, type, containment) but not the actual correct value.

**Examples:**
```javascript
expect(result.length).toBeGreaterThan(0);
expect(result).toContain('success');
expect(typeof result).toBe('object');
expect(result).toHaveProperty('name');
```
```python
assert len(result) > 0
assert 'success' in result
assert isinstance(result, dict)
```

**Why It Matters:** `expect(result.length).toBeGreaterThan(0)` passes whether result is `["Alice"]` or `["CORRUPTED_DATA"]`. The test confirms something exists but not that the right thing exists.

---

### 3. NO_ASSERTION

| Field | Value |
|-------|-------|
| **Severity** | critical |
| **Category** | A — Assertion Weakness |
| **Detection** | Test function body has zero assertion calls |

**Definition:** A test function that calls source code but never asserts on the result. At best it is a smoke test (verifies no crash). At worst it is false confidence.

**Examples:**
```javascript
test('should process data', () => {
  processData(input);  // called but return value ignored
});
```
```python
def test_process_data():
    process_data(input)  # no assert statement
```

**Why It Matters:** This test will pass no matter what `processData` returns, no matter what side effects it has, no matter how broken it is — as long as it does not throw. In coverage reports, the line is "covered." In reality, nothing is verified.

---

## Category B: Test Design

### 4. IMPLEMENTATION_COUPLING

| Field | Value |
|-------|-------|
| **Severity** | error |
| **Category** | B — Test Design |
| **Detection** | Spy/mock targets match the module under test's internal methods |

**Definition:** The test verifies HOW the code works internally rather than WHAT it produces. If the implementation is refactored (same behavior, different internals), the test breaks.

**Examples:**
```javascript
const spy = jest.spyOn(service, '_validateInput');
service.process(data);
expect(spy).toHaveBeenCalledWith(data);
```
```python
with mock.patch.object(service, '_validate') as mock_validate:
    service.process(data)
    mock_validate.assert_called_once()
```

**Why It Matters:** This test passes only if the implementation calls `_validateInput`. If a developer refactors validation into a different pattern (same behavior), this test fails for the wrong reason. Meanwhile, if `_validateInput` has a bug, this test still passes because it only checks that the method was called, not that validation works.

---

### 5. OVER_MOCKING

| Field | Value |
|-------|-------|
| **Severity** | error |
| **Category** | B — Test Design |
| **Detection** | Mock/stub/spy setup lines outnumber assertion lines by 3:1 or more |

**Definition:** So many dependencies are mocked that the test is a tautology. It proves that mocks return what you told them to return, not that the code works.

**Examples:**
```javascript
jest.mock('./database');
jest.mock('./cache');
jest.mock('./logger');
jest.mock('./validator');
jest.mock('./emailService');
database.query.mockResolvedValue([{ id: 1 }]);
cache.get.mockReturnValue(null);
validator.validate.mockReturnValue(true);

const result = await service.getUser(1);
expect(result).toEqual({ id: 1 }); // of course — you told the mock to return this
```

**Why It Matters:** When every dependency is mocked, you are testing that JavaScript correctly calls functions and passes values. You are not testing your business logic. If the real database changes its schema, this test still passes.

---

### 6. BRITTLE_SELECTOR

| Field | Value |
|-------|-------|
| **Severity** | warning |
| **Category** | B — Test Design |
| **Detection** | CSS selectors on generated classes, deep XPath, volatile snapshots |

**Definition:** UI tests that select elements using unstable identifiers that change with builds, frameworks, or refactoring.

**Examples:**
```javascript
expect(screen.getBySelector('.css-1a2b3c')).toBeVisible();
expect(wrapper.find('.MuiButton-containedPrimary')).toHaveLength(1);
```
```python
driver.find_element_by_xpath('/html/body/div[3]/div[1]/span')
```

**Why It Matters:** Generated class names change every build. DOM depth changes with any layout refactor. These tests break constantly for non-bug reasons, training developers to ignore test failures.

---

## Category C: Coverage Gaps

### 7. MISSING_EDGE_CASE

| Field | Value |
|-------|-------|
| **Severity** | warning |
| **Category** | C — Coverage Gaps |
| **Detection** | Source has guards/branches not exercised by any test input |

**Definition:** The source code handles edge cases (null checks, empty arrays, boundary values, error throws), but no test exercises those paths.

**Examples:**
```javascript
// Source has: if (!name) throw new Error('Name required');
// No test ever passes name=null or name=undefined

// Source has: if (items.length === 0) return [];
// No test ever passes an empty array
```

**Why It Matters:** The developer wrote defensive code. Nobody tests whether the defense works. If someone later removes the null check during refactoring, no test fails. The protection silently disappears.

---

### 8. HAPPY_PATH_ONLY

| Field | Value |
|-------|-------|
| **Severity** | warning (escalates to error if source has error handling) |
| **Category** | C — Coverage Gaps |
| **Detection** | All test inputs are valid, well-formed, typical values |

**Definition:** Every test uses normal, valid, well-formed input. No test verifies behavior with bad input, edge values, or error conditions.

**Examples:**
```javascript
test('creates user', () => { createUser({ name: 'Alice', email: 'alice@test.com' }); });
test('creates another user', () => { createUser({ name: 'Bob', email: 'bob@test.com' }); });
// No test with: missing name, invalid email, duplicate email, empty string, SQL injection
```

**Why It Matters:** Happy path tests confirm the code works when everything is perfect. Production is never perfect. Invalid input, network failures, race conditions — these are where bugs live, and happy-path-only tests are blind to all of them.

---

## Category D: Test Integrity

### 9. DUPLICATE_TEST_LOGIC

| Field | Value |
|-------|-------|
| **Severity** | info |
| **Category** | D — Test Integrity |
| **Detection** | 80%+ text similarity between test bodies with trivially different inputs |

**Definition:** Multiple tests with identical assertion patterns that differ only in trivial input variations. They test the same code path repeatedly without increasing coverage.

**Examples:**
```javascript
test('adds 1 + 1', () => { expect(add(1, 1)).toBe(2); });
test('adds 2 + 2', () => { expect(add(2, 2)).toBe(4); });
test('adds 3 + 3', () => { expect(add(3, 3)).toBe(6); });
// Three tests, one code path. Should be parameterized or replaced with edge cases.
```

**Why It Matters:** Duplicate tests create the illusion of thorough coverage. "15 tests passing!" sounds good until you realize they all test the same thing. Those 15 tests could be 3 parameterized cases plus 12 edge case tests that actually find bugs.

---

### 10. TEST_PRIVATE_METHOD

| Field | Value |
|-------|-------|
| **Severity** | warning |
| **Category** | D — Test Integrity |
| **Detection** | Direct access to underscore-prefixed methods or reflection APIs |

**Definition:** Tests that directly access private/internal methods, bypassing the public API. These tests break on any internal refactoring even if external behavior is unchanged.

**Examples:**
```javascript
expect(service._validateEmail('test@test.com')).toBe(true);
const internal = service.__processQueue();
```
```python
result = service._internal_validate(data)
```
```java
Method method = Service.class.getDeclaredMethod("validate");
method.setAccessible(true);
```

**Why It Matters:** Private methods are implementation details. Testing them directly creates fragile tests that resist refactoring. Test the public behavior that relies on the private method instead.

---

### 11. HARDCODED_DEPENDENCY

| Field | Value |
|-------|-------|
| **Severity** | warning |
| **Category** | D — Test Integrity |
| **Detection** | Absolute paths, localhost ports, date literals in test code |

**Definition:** Tests that reference specific file paths, network addresses, or dates that will fail in different environments or at different times.

**Examples:**
```javascript
const data = require('/Users/dev/project/fixtures/data.json');
const response = await fetch('http://localhost:3000/api/users');
const deadline = new Date('2024-01-15T00:00:00Z');
```
```python
with open('/home/dev/data.csv') as f:
    data = f.read()
```

**Why It Matters:** These tests work on one machine, at one point in time. They fail in CI, on other developers' machines, or after the date passes. They are time bombs and environment bombs.

---

### 12. FLAKY_INDICATOR

| Field | Value |
|-------|-------|
| **Severity** | warning |
| **Category** | D — Test Integrity |
| **Detection** | Sleep/delay calls, timing-dependent assertions, random values without seeds |

**Definition:** Patterns that indicate the test may pass or fail non-deterministically.

**Examples:**
```javascript
await new Promise(r => setTimeout(r, 2000));
expect(Date.now() - start).toBeLessThan(100);
const id = Math.random();
```

**Why It Matters:** Flaky tests destroy trust in the test suite. After enough false failures, developers stop investigating failures. A real bug hides among the noise.
