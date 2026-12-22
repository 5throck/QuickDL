# Claude 5.6 tier model refresh — QuickDL (co-utility)

- **Spec ID**: 2026-12-22-claude-5-6-tier-model-refresh-design
- **Status**: Implemented (2026-12-22)
- **Date**: 2026-12-22

## Decision

Align QuickDL's workspace model references with the workspace Claude 3-tier registry refresh:

| Tier | Old | New |
|---|---|---|
| High | `claude-opus-5-5` | `claude-opus-5-6` |
| Medium | `claude-sonnet-5-5` | `claude-sonnet-5-6` |
| Low | `claude-haiku-5-5` | unchanged |

Updated `docs/workspace-schema.json` (`models.claude` and `models.hermes`), tier prose in `AGENTS.md`, `CLAUDE.md`, `docs/context.md` (2.18 → 2.19), and `docs/governance/agents/execution-plan-templates.md`, and regenerated `docs/VERSION_MANIFEST.md`.

## Verification

- `bun scripts/audit.ts` passed.
- No `claude-opus-5-5` / `claude-sonnet-5-5` remain in current model tier prose or schema; historical CHANGELOG and code comments keep old IDs as provenance.
