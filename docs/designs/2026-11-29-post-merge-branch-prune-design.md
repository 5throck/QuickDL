# Post-merge hook — auto-prune merged local PR branches — design

- **Spec ID**: 2026-11-29-post-merge-branch-prune-design
- **Status**: Implemented (2026-11-29)
- **Date**: 2026-11-29
- **Trigger**: User decision ("delete local branches automatically once a PR
  merges") — observed on PR #59: the remote head branch was auto-deleted by
  the delete-merged-branches workflow 3 s after merge, while the local branch
  had to be removed by hand.

## 1. Problem

After a PR merges, GitHub-side cleanup is automatic (delete-merged-branches.yml
removes the remote head branch), but the local clone keeps the branch forever.
Every merge therefore leaves a stale local `pr/*` branch that must be found
and deleted by hand — the exact manual step performed right after PR #59.

## 2. Decision

Add `.githooks/post-merge` (fires after every successful `git pull` merge,
including fast-forward):

1. `git fetch --prune` (non-fatal) — drop tracking refs whose remote branch
   the GitHub workflow already deleted.
2. For each local branch that (a) has upstream config (was pushed), (b) whose
   `origin/<branch>` no longer exists, and (c) is not the current branch or
   main/master: delete with the SAFE `git branch -d` — it refuses unmerged
   branches, so work can never be lost. Refused branches are reported, not
   deleted.
3. Never touches local-only branches (no upstream config) — deletion is scoped
   to the merged-then-remote-deleted signature of the PR lifecycle.
4. Per-invocation opt-out: `HOOKS_SKIP_BRANCH_PRUNE=1 git pull`.
5. Pure bash (matches `.githooks/post-checkout`; no bun dependency on the
   pull path).

Enablement rides the existing mechanism: `git config core.hooksPath .githooks`
(one-time per clone, already the standing procedure for the other five hooks;
already set in this clone).

## 3. Verification (local self-test, all passed)

- merged branch (upstream set, remote ref gone, ancestor of main) → pruned
  with `[post-merge] pruned ...` report;
- unmerged branch (extra commit, upstream set) → kept with `git branch -d
  refused` report;
- `HOOKS_SKIP_BRANCH_PRUNE=1` → no-op;
- scratch branches and their upstream config cleaned up afterwards.

## 4. Non-goals

- Squash-merge cleanup: squash-merged branches are not ancestors of main, so
  `git branch -d` (correctly) refuses them — this repo merges via merge
  commits, so the gap is theoretical here; reported rather than forced.
- `git fetch`-only invocation: git has no post-fetch hook; cleanup runs on
  `git pull`, which is the action that follows a merge anyway.

## 5. Surface coverage (docs/context.md §Coverage)

The hook executes at the git layer, below every agent surface: any surface
that operates this clone through git (human terminal, Claude Code, Gemini
CLI, Codex, Hermes) gets identical behavior on `git pull`. Surfaces that
never run git locally receive no pull event and no cleanup — inherent to the
mechanism, not a reachable gap.
