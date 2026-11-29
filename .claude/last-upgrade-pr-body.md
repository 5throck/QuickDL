## Upgrade delivery

Auto-composed from `.claude/last-upgrade-delivery.json` at delivery time — this body describes exactly the merged content.

- Variant: co-utility
- Template: 0.30.0 → 0.32.2
- Delivered: 220 file(s) at 2026-11-29T00:52:37.124Z

### Delivery footprint

- scripts/ — 47 file(s)
- .claude/ — 27 file(s)
- .codex/ — 26 file(s)
- .gemini/ — 26 file(s)
- .agents/ — 25 file(s)
- .hermes/ — 25 file(s)
- skills/ — 25 file(s)
- (root) — 10 file(s)
- docs/ — 7 file(s)
- .github/ — 2 file(s)

### Decisions

- INFO: 208 / WARN: 109 / ERROR: 8

**Unresolved ERROR dispositions** (CONFLICT/TOMBSTONED: delivery skipped, project copy preserved; BEHAVIOR_REGRESSION: delivered, new sibling-test failure):
- `CLAUDE.md` (MERGE) — adapted skeleton section replace BLOCKED by the instruction-region census (9 line(s)) — delivery SKIPPED, project copy preserved (non-zero exit at completion) — proceed with --disposition adopt-template[=glob], or port the content template-side per the adjudicated-port procedure (sync-overwrite-policy design §6): land it inside a managed zone or skeleton-registry section with a version bump
- `GEMINI.md` (MERGE) — adapted skeleton section replace BLOCKED by the instruction-region census (9 line(s)) — delivery SKIPPED, project copy preserved (non-zero exit at completion) — proceed with --disposition adopt-template[=glob], or port the content template-side per the adjudicated-port procedure (sync-overwrite-policy design §6): land it inside a managed zone or skeleton-registry section with a version bump
- `docs/phase-definitions.md` (DOCS_OVERWRITE) — project-evolved since the last delivery AND template changed — CONFLICT disposition: delivery SKIPPED, project copy preserved
- `agents/qa.md` (SYNC_IF_NEWER: agents/) — equal-version drift on project-evolved content — CONFLICT disposition: restore-to-canonical SKIPPED, project copy preserved
- `agents/backend.md` (SYNC_IF_NEWER: agents/) — equal-version drift on project-evolved content — CONFLICT disposition: restore-to-canonical SKIPPED, project copy preserved
- `agents/frontend.md` (SYNC_IF_NEWER: agents/) — equal-version drift on project-evolved content — CONFLICT disposition: restore-to-canonical SKIPPED, project copy preserved
- `agents/i18n-specialist.md` (SYNC_IF_NEWER: agents/) — equal-version drift on project-evolved content — CONFLICT disposition: restore-to-canonical SKIPPED, project copy preserved
- `skills/script-lifecycle-manager/SKILL.md` (SYNC_IF_NEWER: skills/) — project-evolved since the last delivery AND template changed — CONFLICT disposition: delivery SKIPPED, project copy preserved

_Full inventory: `.claude/last-upgrade-delivery.json` (dev-sync Step 3.9 auto-E5 diff attribution; ERROR dispositions block auto-E5 until resolved)._
