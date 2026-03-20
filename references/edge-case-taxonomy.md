# Edge Case Taxonomy

Systematic categories of edge cases that Agent-Litmus checks for coverage. Used by the edge-detector agent and the /litmus-edge command.

---

## 1. Null / Undefined / None

The most fundamental edge case. Every parameter that accepts a reference type could receive null.

| Language | Null Forms |
|----------|-----------|
| JavaScript/TypeScript | `null`, `undefined`, missing property |
| Python | `None` |
| Go | `nil` |
| Java | `null` |
| Rust | `None` (Option) |

**What to check:**
- Each function parameter as null/undefined
- Optional parameters omitted entirely
- Nested access: `user.address.city` when `address` is undefined
- Return values from dependencies that could be null
- Nullable fields in objects/structs

**Risk if untested:** TypeError, NullPointerException, nil pointer dereference, segfault. Often the #1 source of runtime errors.

---

## 2. Empty Collections

The boundary between "nothing" and "something."

| Type | Empty Form |
|------|-----------|
| String | `""` (empty string) |
| Array/List | `[]` |
| Object/Dict/Map | `{}` |
| Set | `new Set()` / `set()` |
| Buffer | `Buffer.alloc(0)` / `b""` |

**What to check:**
- Function receives empty array when it expects items
- Empty string where non-empty expected
- Empty object where properties expected
- Single-element collection (boundary)
- Whitespace-only string: `"   "`, `"\t"`, `"\n"`

**Risk if untested:** Index out of bounds, division by zero (averaging empty list), incorrect "no results" messaging, silent data loss.

---

## 3. Boundary Values

The edges of valid ranges where off-by-one errors live.

**Numeric boundaries:**
| Value | Why It Matters |
|-------|---------------|
| `0` | Division, array index, falsy in JS |
| `-1` | Array index, signed/unsigned confusion |
| `1` | Minimum positive, loop start |
| `Number.MAX_SAFE_INTEGER` | Integer overflow |
| `Number.MIN_SAFE_INTEGER` | Negative overflow |
| `Infinity` / `-Infinity` | Math operations break |
| `NaN` | Comparison breaks (`NaN !== NaN`) |
| `0.1 + 0.2` | Floating point (0.30000000000000004) |

**String boundaries:**
| Value | Why It Matters |
|-------|---------------|
| Single character `"a"` | Minimum valid string |
| Very long string (10K+) | Buffer overflow, performance |
| Unicode: `"cafe\u0301"` vs `"caf\u00e9"` | Normalization |
| Special chars: `"<script>"`, `"'; DROP TABLE"` | Injection |
| Emoji: `"\ud83d\ude00"` | Multi-byte characters |

**Array boundaries:**
| Value | Why It Matters |
|-------|---------------|
| Index `0` | First element |
| Index `length - 1` | Last element |
| Index `length` | Off-by-one (out of bounds) |
| Index `-1` | Some languages wrap, others crash |

---

## 4. Error Paths

Every `try/catch`, `throw`, `raise`, `return error` in source code represents an error path that should be tested.

**Categories:**
- **Validation errors:** Invalid input format, missing required fields
- **Business logic errors:** Insufficient funds, duplicate entry, expired token
- **External dependency errors:** Network timeout, database connection refused, file not found
- **Resource errors:** Out of memory, disk full, rate limited
- **Permission errors:** Unauthorized, forbidden, insufficient privileges

**What to check:**
- Each `throw` / `raise` / `return err` — is there a test that triggers it?
- Each `catch` block — is there a test that exercises the recovery logic?
- Error message content — does a test verify the message?
- Error propagation — does a test verify errors bubble up correctly?

**Risk if untested:** Silent failures, wrong error messages, unhandled promise rejections, stack traces in production UI.

---

## 5. Type Coercion (Dynamic Languages)

In JavaScript and Python, types are fluid. Functions may receive unexpected types.

| Expected | Received | Behavior |
|----------|----------|----------|
| Number | String `"42"` | JS: `"42" + 1 = "421"` |
| Number | String `""` | JS: `"" * 1 = 0` |
| Boolean | Number `0` | JS/Python: falsy |
| String | Number `0` | JS: `"" == 0` is true |
| Array | Single value | No `.map()` method |
| Object | `null` | `null.property` throws |

**What to check:**
- String where number expected (and vice versa)
- Boolean-ish values: `0`, `""`, `false`, `null`, `undefined`
- Array where single value expected
- Nested type mismatches in complex objects

**Risk if untested:** Wrong calculations, silent type conversion, `NaN` propagation, `[object Object]` in output.

---

## 6. Concurrency / Timing

Tests that verify behavior under concurrent or time-sensitive conditions.

**Categories:**
- **Race conditions:** Two operations on shared state
- **Ordering:** Events arriving out of expected order
- **Timeout:** Operation taking longer than allowed
- **Retry:** Behavior after N failures then success
- **Debounce/throttle:** Rapid repeated calls

**What to check:**
- Simultaneous calls to the same function with shared state
- Callback/promise resolution order
- Behavior when timeout fires before response
- Behavior when retry limit is reached
- Idempotency: calling the same operation twice

**Risk if untested:** Data corruption, lost updates, deadlocks, intermittent failures in production.

---

## 7. State Transitions

For stateful components, the transitions between states are edge cases.

**Common state machines:**
```
IDLE -> LOADING -> SUCCESS
IDLE -> LOADING -> ERROR -> RETRY -> LOADING -> SUCCESS
INITIALIZED -> RUNNING -> PAUSED -> RUNNING -> STOPPED
OPEN -> CLOSED (connection)
PENDING -> APPROVED -> REJECTED (workflow)
```

**What to check:**
- Each valid transition: does the system handle it correctly?
- Invalid transitions: what happens if you call `pause()` when `IDLE`?
- Re-entry: returning to a previous state (does it reset properly?)
- Terminal states: can you transition out of `STOPPED`?
- Rapid transitions: `LOADING` -> `SUCCESS` -> `LOADING` in quick succession

**Risk if untested:** Stuck states, resource leaks, UI showing stale data, impossible state combinations.

---

## 8. Security Edge Cases

Inputs designed to exploit common vulnerabilities. Particularly relevant for functions that handle user input, query construction, or file operations.

| Attack Vector | Example Input | Risk |
|--------------|---------------|------|
| SQL injection | `' OR 1=1 --`, `'; DROP TABLE users --` | Data breach, data loss |
| XSS payloads | `<script>alert(1)</script>`, `<img onerror=alert(1)>` | Session hijacking, defacement |
| Path traversal | `../../../etc/passwd`, `..\..\windows\system32` | Unauthorized file access |
| Command injection | `; rm -rf /`, `` `whoami` ``, `$(cat /etc/passwd)` | Remote code execution |
| Prototype pollution | `__proto__`, `constructor.prototype` | Object manipulation, DoS |

**What to check:**
- Does the function sanitize or reject these inputs?
- Are parameterized queries used instead of string concatenation?
- Are file paths resolved and validated against a whitelist?
- Is user input ever passed to `exec`, `eval`, or shell commands?

**Risk if untested:** Full system compromise, data exfiltration, privilege escalation.

---

## Priority Matrix

When time is limited, prioritize edge cases by risk:

| Priority | Category | Rationale |
|----------|----------|-----------|
| P0 | Null/undefined | #1 runtime error source |
| P0 | Error paths | Silent failures in production |
| P1 | Boundary values | Off-by-one bugs |
| P1 | Empty collections | Index/math errors |
| P2 | Type coercion | Dynamic language bugs |
| P2 | State transitions | Stateful component bugs |
| P3 | Concurrency | Hard to reproduce but critical |
