# QuickDL restructure: src/ layout, graft→trail, lean roster, doc pruning — design

- **Spec ID**: 2026-11-19-quickdl-restructure-design
- **Status**: Implemented (2026-11-19); designLint disablement re-adjudicated 2026-11-29 — STAYS DISABLED (§5, T-20261129-012)
- **Date**: 2026-11-19
- **Scope**: QuickDL project (L3, co-develop 0.30.0) + upstream reflection into ai_workspace templates

## 1. Problem

The workspace adoption (2026-11-19) delivered the full co-develop surface onto a small
utility project. Four friction areas emerged: (a) flat root layout mixing Python app code
with repo meta; (b) graft-era residue after the vendor renamed to trail (0.28–0.29);
(c) a 16-agent roster where 10 template-generic agents duplicate QuickDL's domain team;
(d) delivered design-system/procedure/engagement docs with no bearing on a utility app.

## 2. Decisions

1. **src/ layout**: all Python modules + runtime assets (`locales/`, `templates/`, `static/`)
   move under `src/`. Flask default discovery keeps working (app.py adjacent to its
   templates). `downloads/` and `.venv`/`requirements.txt` stay at the repo root —
   runtime output and environment are repo-level, not source. `i18n.py` resolves
   `locales/` via `__file__`, so co-locating locales under `src/` requires no code change.
2. **graft → trail (R2.4)**: `trail init --yes` rewrites AGENTS/GEMINI markers, MCP entries
   and hooks; graft permissions/cache removed. `.mcp.json` deletion is confirmed via the
   upgrade engine's tombstone mechanism (trail MCP lives in `.claude/settings.json`).
3. **Roster**: keep pm, backend, frontend, qa, security (security-monitor absorbed as an
   ongoing-monitoring section of security.md); use the delivered workspace-standard
   `i18n-specialist` instead of QuickDL's `i18n` (fork-avoidance). The 10 template-generic
   agents are tombstoned, not deleted-locally — later waves skip them.
4. **i18n knowledge upstream**: QuickDL's runtime-loader sync check (i18n.py `SUPPORTED`
   ↔ `locales/*.json`) is generalized into common `i18n-audit` 1.0.2 ("Runtime Loader
   Sync" step); project-specific locale doctrine stays in `docs/context.md` §i18n System.
5. **Doc pruning**: design-system/procedure/engagement assets tombstoned (list in §3);
   gate-referenced docs (VERSION_MANIFEST, skill-graph, workspace-schema, phase-definitions,
   standards/, governance/) retained.
6. **designLint**: disabled via `variant.json designLint {enabled:false}` — QuickDL ships
   deliberately token-free vanilla CSS; the design-token gate presumes a design-system
   variant posture. (Re-adjudicated 2026-11-29 post-U-20261129-001: STAYS DISABLED — §5.)
7. **co-utility variant** (upstream): new `templates/co-utility` (beta, variant_type
   `utility` registered) carrying the utility doctrine (from the archived QuickDL
   CONSTITUTION.md) + specialization areas, WITHOUT re-delivering the pruned doc set.

## 3. Tombstone set

docs/{design-foundation.md, design-tokens.template.css, components.template.md,
screen-patterns.template.md, benchmark-fixtures/, stack-profile.json,
privacy-design-checklist.md, privacy-design-checklist_ko.md, country-profiles.md,
procedure-schema-spec.md, user-guide.md, user-guide_ko.md, README.template.md,
README_ko.template.md, handoff-spec.md, handoff-spec_ko.md}, .mcp.json,
agents/{architect,code-writer,test-runner,stack-setup,designer,automation-engineer,
design-system-lead,contract-gate-engineer,i18n,security-monitor}.md.

## 4. Verification

- `bun scripts/audit.ts` (full) exit 0; `pytest tests/ -q` 111 passed
- `trail check` clean; co-deck `download-videos.ts selftest` OK against src/ layout
- tombstone paths skip silently-but-visibly (TOMBSTONED_SKIP) at the next upgrade wave

## 5. Re-adjudication: designLint stays disabled (2026-11-29, T-20261129-012)

Trigger: U-20261129-001 landed upstream (ai_workspace PR #2249) and made the
blocking design-lint gate functional fleet-wide — the old disablement rationale
("the gate is a silent SKIP anyway; the scanRoots default is dead") is obsolete.
The ticket required a fresh enable-vs-stay-disabled ruling with the recorded
policy updated either way.

**Ruling: STAY DISABLED.** Measured today on this checkout (origin/main db799e1,
template 0.32.2 wave delivered, audit.ts/design-lint.ts v2.6.0 both post-U-001):

- **UI surface (real but small)**: `src/static/css/styles.css` (480 lines) +
  `src/templates/index.html` (76 lines). One stylesheet, ~48 raw hex literals;
  a `:root` custom-property block exists but most values are inlined
  (gradients, rgba overlays, px lengths).
- **Cost of enabling now** (the co-design/co-game precedent shape:
  `variant.json designLint {enabled:true, scanRoots:["src"]}`):
  `bun scripts/design-lint.ts --dir src` = **141 should-be-token findings**
  (token-usage FAIL, NEEDS REMEDIATION) on pre-existing, shipped styling.
  Enabling would turn the blocking audit gate permanently red, or require
  ~141 allowlist entries — both strictly worse governance than a documented
  disablement for a single-page utility UI with no design-system posture.
- **Cost of staying disabled post-U-001**: one loud line per audit run —
  `[SKIP] Design-lint gate: disabled (variant.json designLint.enabled) —
  skipped` — no longer a silent skip. Styling stays ungoverned by the token
  gate; the qualitative gates (accessibility baseline, universal design
  review per docs/context.md) still apply to any UI change.
- **Re-adjudication trigger**: enable when `src/` adopts a token SSOT
  (tokens.json or a declared docs/design/ suite per the Design Foundation
  framework) or the UI surface grows beyond the current single stylesheet —
  re-run the measurement above and re-rule then.

`variant.json` is intentionally NOT changed in this ruling (the
`{enabled:false}` block is the governing config; JSON carries no rationale, so
this section is the recorded policy).
