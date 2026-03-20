# Agent-Litmus — Internal Architecture

> "The test your tests have to pass."

Test quality governance for AI agent workflows. Detects hollow assertions, missing edge cases, and green-bar theater across 12 violation types.

## Commands → Skills → Agents

| Command | Skill | Agent | Purpose |
|---------|-------|-------|---------|
| `/litmus-scan` | test-audit | assertion-analyzer | Scan test file for 12 violation types |
| `/litmus-edge` | edge-analysis | edge-detector | Map edge cases, check coverage |
| `/litmus-strength` | strength-analysis | mutation-reasoner | Thought-experiment mutation testing |
| `/litmus-fix` | test-fix | test-improver | Generate improved test code |
| `/litmus-report` | test-report | quality-aggregator | Batch audit, compute TQS |

## 12 Violation Types

### Category A — Assertion Weakness
| Type | Severity | Detection |
|------|----------|-----------|
| HOLLOW_ASSERTION | error | toBeDefined(), not None — existence only |
| WEAK_ASSERTION | warning | length > 0, contains — partial check |
| NO_ASSERTION | critical | Test with zero assertions |

### Category B — Test Design
| Type | Severity | Detection |
|------|----------|-----------|
| IMPLEMENTATION_COUPLING | error | spyOn internal methods |
| OVER_MOCKING | error | Mock:assertion ratio > 3:1 |
| BRITTLE_SELECTOR | warning | Generated CSS, deep XPath |

### Category C — Coverage Gaps
| Type | Severity | Detection |
|------|----------|-----------|
| MISSING_EDGE_CASE | warning | Source guards with no test |
| HAPPY_PATH_ONLY | warning/error | All valid inputs, no error tests |

### Category D — Test Integrity
| Type | Severity | Detection |
|------|----------|-----------|
| DUPLICATE_TEST_LOGIC | info | 80%+ similar test bodies |
| TEST_PRIVATE_METHOD | warning | _private access |
| HARDCODED_DEPENDENCY | warning | Absolute paths, localhost, dates |
| FLAKY_INDICATOR | warning | Sleep, timing, unseeded random |

## Assertion Classification

| Level | Definition | Example |
|-------|-----------|---------|
| STRONG | Specific values, structure, errors | `expect(x).toBe(42)` |
| WEAK | Partial properties | `expect(x.length).toBeGreaterThan(0)` |
| HOLLOW | Existence only | `expect(x).toBeDefined()` |

See `references/assertion-classification.md` for full framework-specific rules.

## Test Quality Score (TQS)

```
TQS = assertion_strength * 0.40 + violation_penalty * 0.30 + edge_coverage * 0.30
```

| Component | Calculation |
|-----------|-------------|
| assertion_strength | 100 - (weak_pct * 1) - (hollow_pct * 2) |
| violation_penalty | 100 - (critical * 15) - (error * 8) - (warning * 3) - (info * 1) |
| edge_coverage | Tested edges / total edges * 100 |

All component scores are floored at 0 (no negative values). The final TQS is capped at 100.

**Verdicts:**
- PROTECTED: TQS >= 80
- AT_RISK: TQS 50-79
- EXPOSED: TQS < 50

## Scan Verdicts

- **EFFECTIVE:** 0 errors, 0 criticals, 70%+ strong assertions
- **WEAK:** Has errors but some strong assertions
- **HOLLOW:** 50%+ hollow/weak assertions OR any critical

## Edge Verdicts

- **COVERED:** 80%+ edge case coverage
- **GAPS:** 40-79%
- **EXPOSED:** <40%

## Strength Verdicts

- **STRONG:** 80%+ mutations caught
- **MODERATE:** 40-79%
- **THEATER:** <40%

## File Structure

```
Agent-Litmus/
├── .claude/
│   ├── commands/          # 5 slash commands
│   ├── skills/            # 5 skill workflows
│   └── agents/            # 5 agent definitions
├── .claude-plugin/        # Plugin metadata + hooks
├── references/            # Violation types, assertion rules, edge taxonomy
├── templates/             # litmus-protocol.yaml configuration
├── prompts/               # LLM-agnostic prompt versions
├── adapters/              # Claude Code, Codex, Cursor, Aider, Generic
├── install.sh             # Auto-detect CLI installer
├── CLAUDE.md              # This file
├── CONTRIBUTING.md        # How to extend
└── README.md              # Public-facing docs
```

## State Management

Agent-Litmus is stateless by default. Each command reads files, analyzes, and outputs results. No persistent state is required.

Optional: The `/litmus-report` command can save results to `.litmus/` for baseline comparisons.

## Configuration

Override defaults in `templates/litmus-protocol.yaml`:
- Violation severity overrides
- Test file discovery patterns
- Source-to-test mapping strategies
- TQS thresholds and scoring weights
- Ignore patterns
