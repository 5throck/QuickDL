# Remove delete-merged-branches workflow (superseded by native GitHub setting) — design

- **Spec ID**: 2026-11-29-remove-delete-merged-branches-workflow-design
- **Status**: Implemented (2026-11-29)
- **Date**: 2026-11-29
- **Trigger**: User decision — enable the native GitHub repo setting and drop
  the now-redundant custom workflow (removal PR approved after
  `delete_branch_on_merge` was enabled via API).

## 1. Problem

`.github/workflows/delete-merged-branches.yml` (ported from Projects/co-abap
via T-20261011-005; delivered with the co-utility 0.30.0 template upgrade,
2026-11-19) deleted merged PR head branches via a `pull_request: closed`
workflow — i.e. ~5–15 s AFTER the merge (observed: 7 s on PR #59, 11 s on
PR #60).

GitHub's native repo setting `delete_branch_on_merge` performs the same
deletion server-side at the merge instant. The setting was enabled on this
repo on 2026-11-29 (`false` → `true`, via `gh api -X PATCH
repos/5throck/QuickDL`; repo-settings change, not a git-tracked artifact).

With the setting on, the workflow is redundant, and its post-merge delay is
actively harmful: it raced the new `.githooks/post-merge` local-prune hook
(design: 2026-11-29-post-merge-branch-prune-design.md) — a pull issued within
the workflow's execution window saw the remote branch as still alive, so the
local branch was not pruned (PR #60 live test). Native instant deletion
closes that race.

## 2. Decision

- Delete `.github/workflows/delete-merged-branches.yml`. The native setting
  covers its event leg exactly (merged-PR head branches only; closed-unmerged
  branches are kept by both). Its `workflow_dispatch` sweep leg has no
  backlog to clean (verified: `git ls-remote --heads origin` returns only
  `main`).
- Update the stale `delete-merged-branches.yml` posture reference in the
  `release.yml` header comment (posture itself unchanged: SHA-pinned actions,
  gh CLI for GitHub API calls).
- `.claude/last-upgrade-delivery.json` / `.claude/adopt-project-decisions.json`
  references are historical delivery logs — deliberately left untouched.

## 3. Known drift risk

The workflow was template-delivered (co-utility 0.30.0). A future template
reconciliation may re-deliver it; if that happens, either re-remove at the
project level or take the replacement upstream via the L2 template request
path (upstream request / variant template update). Not actioned now — this
PR documents the deliberate local drift.

## 4. Verification

`bun scripts/audit.ts --skip-memory` exit 0 (workflow permission hygiene now
scans 2 workflow files); `pytest tests/ -q` 111 passed;
`git ls-remote --heads origin` → only `main`. Live behavior verified on the
next merged PR: head branch deleted at merge instant, local branch pruned by
the post-merge hook on the following pull.
