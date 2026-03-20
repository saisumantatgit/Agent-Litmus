# PIR-001: TQS Scoring Ambiguity — Specification Lived in Implementation

## Metadata

| Field | Value |
|-------|-------|
| **PIR ID** | PIR-001 |
| **Date** | 2026-03-20 |
| **Severity** | P2 |
| **Status** | Final |
| **Incident date** | 2026-03-19 |
| **Detection date** | 2026-03-19 |
| **Resolution date** | 2026-03-20 |

## Zone Check

| Dimension | Status | Notes |
|-----------|--------|-------|
| **Severity** | P2 | Core scoring formula ambiguous across docs |
| **Containment** | Contained | All docs now consistent |
| **Blast Radius** | CLAUDE.md, README, litmus-protocol.yaml, violation taxonomy, commands | Pre-release; no external users affected |

## 1. Summary

The TQS formula's floor-at-zero rule was documented only in `quality-aggregator.md`, not in CLAUDE.md, README, or litmus-protocol.yaml, meaning different LLM runs could compute different scores for the same test suite. Additionally, HAPPY_PATH_ONLY was listed under both Error and Warning severity, violation_penalty aggregation scope was unspecified, and canonical prompts were thinner than adapter commands — inverting the "prompts are canonical" convention. All issues were remediated in a single pass.

## 2. Timeline

| Time | Event | Actor |
|------|-------|-------|
| 2026-03-19 AM | Agent-Litmus v1.0.0 initial implementation completed | Developer |
| 2026-03-19 PM | Code review identified TQS floor-at-zero only in quality-aggregator.md | Reviewer |
| 2026-03-19 PM | HAPPY_PATH_ONLY dual-severity and aggregation ambiguity flagged | Reviewer |
| 2026-03-20 | All docs updated, commands synced, edge taxonomy extended | Developer |

## 3. Five Whys

1. **Why?** — TQS floor-at-zero rule was missing from CLAUDE.md, README, and litmus-protocol.yaml.
2. **Why?** — The rule was authored inside the quality-aggregator agent prompt and assumed to propagate to other docs.
3. **Why?** — No cross-document verification step existed in the authoring workflow.
4. **Why?** — HAPPY_PATH_ONLY appeared in both Error and Warning severity lists due to copy-paste during violation taxonomy construction.
5. **Why?** -> **ROOT CAUSE:** Specification lived in implementation (agent prompt) rather than in the canonical definition layer (CLAUDE.md + template). Without a single source of truth at the spec level, downstream docs diverged silently.

## 4. Blast Radius

| Radius | Affected | How |
|--------|----------|-----|
| Direct | TQS computation | Different LLM runs could produce different scores for identical inputs |
| Adjacent | HAPPY_PATH_ONLY classification | Ambiguous severity means inconsistent violation_penalty deductions (8 vs 3 points) |
| Downstream | `/litmus-report` consumers | TQS verdicts (PROTECTED/AT_RISK/EXPOSED) unreliable if score varies |
| Potential (if undetected) | Product credibility | A test quality tool with ambiguous scoring is self-undermining |

## 5. Prompt Forensics

### Triggering input
```
/litmus-report --path src/
```

### Expected vs actual
- Expected: TQS score deterministic across runs — floor-at-zero applied consistently, HAPPY_PATH_ONLY counted at one severity level, aggregation scope explicit.
- Actual: LLM could interpret missing floor rule as allowing negatives, could deduct HAPPY_PATH_ONLY as error (8 pts) or warning (3 pts) depending on which doc it read, and could aggregate violation_penalty per-file or project-wide with no guidance.

## 6. What Went Well

- quality-aggregator.md had the correct floor-at-zero specification — the rule existed, just not where it needed to be.
- Code review caught all four issues before any release to external users.
- The remediation was straightforward because the agent-level spec was correct; it just needed promotion to canonical docs.

## 7. What Went Wrong

- **Spec inversion:** The agent prompt became the authoritative spec instead of CLAUDE.md/template. This violates the suite-wide "prompts are canonical" convention in the opposite direction — implementation detail masquerading as specification.
- **Copy-paste error:** HAPPY_PATH_ONLY severity was duplicated across Error and Warning lists without reconciliation.
- **Aggregation gap:** violation_penalty scope (per-file vs project-wide) was never specified anywhere.
- **Command drift:** Canonical prompt commands were thinner than adapter commands, inverting the convention that adapters wrap prompts, not extend them.

## 8. Where We Got Lucky

- Caught pre-release. No external users were exposed to inconsistent scoring.
- The ambiguity was structural (missing docs), not logical (wrong formula). The fix was additive, not corrective.
- All four issues were in the same product at the same maturity stage, so a single remediation pass resolved everything.

## 9. Remediation

### Immediate fix
- Added floor-at-zero rule to CLAUDE.md TQS section with explicit statement: "All component scores are floored at 0 (no negative values)."
- Fixed HAPPY_PATH_ONLY to Warning-only severity across all docs.

### Permanent fix
- TQS formula, component calculations, floor rule, and aggregation method now specified in CLAUDE.md (canonical), README, and litmus-protocol.yaml.
- violation_penalty aggregation clarified as project-wide (sum all violations across all files, apply once).
- Canonical prompt commands synced to match adapter commands — no adapter may exceed canonical scope.
- Edge-case taxonomy extended with boundary conditions.

### Detection improvement
- Cross-document consistency check added to the authoring workflow: any scoring rule must appear in CLAUDE.md, README, and template before the agent prompt.

## 10. Action Items

| # | Action | Priority | Owner | Due | Status |
|---|--------|----------|-------|-----|--------|
| 1 | Floor-at-zero in CLAUDE.md, README, litmus-protocol.yaml | P1 | Developer | 2026-03-20 | Done |
| 2 | HAPPY_PATH_ONLY fixed to Warning-only | P1 | Developer | 2026-03-20 | Done |
| 3 | violation_penalty aggregation scope specified (project-wide) | P1 | Developer | 2026-03-20 | Done |
| 4 | Canonical commands synced with adapter commands | P2 | Developer | 2026-03-20 | Done |
| 5 | Edge-case taxonomy extended | P2 | Developer | 2026-03-20 | Done |

## 11. Lessons Learned

1. **Specification must live above implementation.** When a scoring rule exists only in an agent prompt, it is an implementation detail, not a spec. Canonical docs (CLAUDE.md, templates) must be the authoritative source; agent prompts must reference them, not define them.
2. **Cross-document consistency is a first-class concern.** Copy-paste between severity lists produced the HAPPY_PATH_ONLY dual-severity bug. Any taxonomy that appears in multiple locations needs a single-source-of-truth pattern with explicit references, not duplicated content.
3. **"Prompts are canonical" cuts both ways.** The convention means prompts define what adapters wrap — but it also means prompts must be complete. Thinner prompts than adapters is just as wrong as thinner adapters than prompts.
