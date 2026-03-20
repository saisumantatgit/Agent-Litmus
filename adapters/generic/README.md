# Agent-Litmus — Generic Adapter

> "The test your tests have to pass."

Use this adapter to integrate Agent-Litmus with any AI coding assistant not specifically supported.

## Integration Steps

### 1. Add to System Prompt

Copy the contents of `prompts/litmus-scan.md` (or any command's prompt) into your assistant's system prompt or instructions.

### 2. Provide References

Make the following reference files available to your assistant:
- `references/violation-types.md` — All 12 violation type definitions
- `references/assertion-classification.md` — STRONG/WEAK/HOLLOW classification rules
- `references/edge-case-taxonomy.md` — Edge case categories and examples

### 3. Configure Protocol

Copy `templates/litmus-protocol.yaml` to your project root as `.litmus-protocol.yaml` and customize:
- Violation severity overrides
- Test file patterns for your project
- Source-to-test mapping rules
- TQS thresholds and scoring weights

### 4. Use Commands

Instruct your assistant with these commands:
- "Run a litmus-scan on `path/to/test.test.ts`"
- "Run litmus-edge on `path/to/source.ts`"
- "Run litmus-strength on `path/to/test.test.ts`"
- "Run litmus-fix on `path/to/test.test.ts`"
- "Run litmus-report on this project"

### 5. Expected Behavior

Your assistant should:
1. Read the test file (and auto-detect the source file)
2. Classify all assertions as STRONG/WEAK/HOLLOW
3. Detect violations from the 12-type taxonomy
4. Output a structured report with verdict, violations, and recommendations

## Supported Platforms

| Platform | Adapter | Location |
|----------|---------|----------|
| Claude Code | Native plugin | `adapters/claude-code/` |
| OpenAI Codex | AGENTS.md | `adapters/codex/` |
| Cursor | Rules file | `adapters/cursor/` |
| Aider | Config file | `adapters/aider/` |
| Other | This guide | `adapters/generic/` |

## Prompt Files

For copy-paste integration, use the LLM-agnostic prompts in `prompts/`:
- `prompts/litmus-scan.md`
- `prompts/litmus-edge.md`
- `prompts/litmus-strength.md`
- `prompts/litmus-fix.md`
- `prompts/litmus-report.md`
