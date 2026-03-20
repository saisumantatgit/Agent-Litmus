# Assertion Classification Reference

How Agent-Litmus classifies assertions as STRONG, WEAK, or HOLLOW across test frameworks.

---

## Classification Criteria

| Level | Definition | Protection | Example Pattern |
|-------|-----------|------------|-----------------|
| **STRONG** | Verifies specific values, structure, error messages, or state transitions | High — catches regressions | `expect(x).toBe(42)` |
| **WEAK** | Verifies partial properties (length, type, containment) | Low — catches catastrophic failures only | `expect(x.length).toBeGreaterThan(0)` |
| **HOLLOW** | Verifies only existence or truthiness | Near-zero — passes for almost any result | `expect(x).toBeDefined()` |

---

## Jest / Vitest / Mocha+Chai

### STRONG
```javascript
expect(result).toBe(42);
expect(result).toEqual({ name: 'Alice', age: 30 });
expect(result).toStrictEqual(expected);
expect(fn).toThrow('Specific error message');
expect(fn).toThrowError(/pattern/);
expect(result).toMatchObject({ id: expect.any(Number), name: 'Alice' });
expect(result).toHaveLength(3);           // specific length
expect(mock).toHaveBeenCalledWith('arg1', 'arg2');  // specific args
expect(result.name).toBe('Alice');
expect(result).toEqual(expect.arrayContaining([{ id: 1 }, { id: 2 }]));
```

### WEAK
```javascript
expect(result.length).toBeGreaterThan(0);
expect(result).toContain('something');     // substring/element check
expect(typeof result).toBe('object');
expect(result).toHaveProperty('name');     // property exists, value unchecked
expect(result).toBeInstanceOf(Array);
expect(result).toMatch(/partial/);         // partial regex
expect(mock).toHaveBeenCalled();           // called but args unchecked
expect(mock).toHaveBeenCalledTimes(1);     // call count only
```

### HOLLOW
```javascript
expect(result).toBeDefined();
expect(result).toBeTruthy();
expect(result).not.toBeNull();
expect(result).not.toBeUndefined();
expect(result).not.toBeFalsy();
expect(result).toBeTruthy();               // after async call
```

---

## Pytest

### STRONG
```python
assert result == 42
assert result == {'name': 'Alice', 'age': 30}
assert result == expected
with pytest.raises(ValueError, match='Specific message'):
    function(bad_input)
assert result.name == 'Alice'
assert result == pytest.approx(3.14, abs=0.01)
assert sorted(result) == [1, 2, 3]
```

### WEAK
```python
assert len(result) > 0
assert 'success' in result
assert isinstance(result, dict)
assert hasattr(result, 'name')
assert result  # truthy check on non-empty collection
assert any(item.id == 1 for item in result)
```

### HOLLOW
```python
assert result is not None
assert result
assert bool(result)
assert result is not False
```

---

## Go testing

### STRONG
```go
if result != 42 { t.Errorf("expected 42, got %d", result) }
if result.Name != "Alice" { t.Fatalf("expected Alice, got %s", result.Name) }
if !reflect.DeepEqual(result, expected) { t.Errorf("mismatch") }
if err == nil || err.Error() != "expected error" { t.Error("wrong error") }
assert.Equal(t, 42, result)               // testify
assert.EqualValues(t, expected, result)
assert.ErrorContains(t, err, "specific message")
```

### WEAK
```go
if len(result) == 0 { t.Error("empty result") }
if result == nil { t.Fatal("nil result") }   // only checks non-nil
assert.NotEmpty(t, result)
assert.IsType(t, &User{}, result)
assert.Contains(t, result, "partial")
assert.Greater(t, len(result), 0)
```

### HOLLOW
```go
if result == nil { t.Fatal("result is nil") }  // nil check only when value is verifiable
assert.NotNil(t, result)
assert.True(t, result != nil)
```

---

## JUnit (Java)

### STRONG
```java
assertEquals(42, result);
assertEquals("Alice", result.getName());
assertArrayEquals(expected, result);
assertThrows(IllegalArgumentException.class, () -> service.process(null));
assertEquals("Specific message", exception.getMessage());
assertIterableEquals(expected, result);
assertTrue(result.isActive(), "User should be active");  // with meaningful message + boolean method
```

### WEAK
```java
assertTrue(result.size() > 0);
assertTrue(result.contains("something"));
assertInstanceOf(User.class, result);
assertTrue(result instanceof Map);
assertFalse(result.isEmpty());
```

### HOLLOW
```java
assertNotNull(result);
assertTrue(result != null);
assertFalse(result == null);
```

---

## Rust

### STRONG
```rust
assert_eq!(result, 42);
assert_ne!(result, 0);
assert!(matches!(result, Ok(value) if value > 0));
assert!(matches!(result, Err(MyError::NotFound)));
assert_eq!(result.name, "Alice");
```

### WEAK
```rust
assert!(result.len() > 0);
assert!(result.is_ok());
assert!(result.contains("partial"));
```

### HOLLOW
```rust
assert!(result.is_some());
assert!(option.is_some());
```

**Classification rules:**
- `assert_eq!` — STRONG (checks specific value)
- `assert_ne!` — STRONG (verifies value is not a specific incorrect result)
- `assert!(x)` — WEAK (bare boolean/truthiness check)
- `assert!(matches!(x, Pattern))` — STRONG (pattern matching against specific variant)

---

## Context-Dependent Classification

Some assertions shift classification based on context:

| Assertion | Default | Upgrades to STRONG when... |
|-----------|---------|---------------------------|
| `expect(x).toHaveLength(N)` | WEAK | N is the exact expected count, not just > 0 |
| `expect(fn).toHaveBeenCalled()` | WEAK | Combined with argument checks |
| `assert isinstance(x, T)` | WEAK | T is a specific custom class, not a built-in |
| `expect(x).toContain(y)` | WEAK | y is the complete expected content |
| `expect(x).toBeTruthy()` | HOLLOW | x is a boolean and the test is checking a boolean condition |

## Edge Cases in Classification

- `expect(result).toEqual({})` is STRONG (checks for empty object specifically)
- `expect(result).toEqual([])` is STRONG (checks for empty array specifically)
- `expect(result).toBe(true)` is STRONG (checks specific boolean)
- `expect(result).toBe(0)` is STRONG (checks specific numeric value)
- `expect(result).toBeFalsy()` is HOLLOW (too many values are falsy)
