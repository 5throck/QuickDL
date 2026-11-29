# Tag-triggered release pipeline — design

- **Spec ID**: 2026-11-29-tag-triggered-release-design
- **Status**: Implemented (2026-11-29)
- **Date**: 2026-11-29
- **Trigger**: User decision ("make GitHub tags work" — tag pushes currently do
  nothing on GitHub); chosen option: tag push → automated release.

## 1. Problem

Pushing a `v*` tag to `5throck/QuickDL` does nothing. `ci.yml` triggers only on
`pull_request`, branch `push` (main/master), and `workflow_dispatch` — tag
pushes match none of them. Releases were therefore cut by hand (`v1.0.1` was
created via a manual `gh release create`), which relies on the operator
remembering to run the test suite first and typing the notes correctly, and
leaves no workflow evidence tying a release to a green test run.

## 2. Decision

Add `.github/workflows/release.yml`, triggered by `push` on `tags: ["v*"]`:

- **Test job** (`contents: read`): a mirror of `ci.yml`'s `test` job — same
  pinned action SHAs, Python matrix `["3.10", "3.12", "3.14"]`, dependency
  install, i18n key audit, `pytest tests/ -v` — run against the exact commit
  the tag names, so a release can only publish from a commit that passes the
  project's own test gate.
- **Release job** (`needs: test`, `contents: write`): publishes via the
  `gh` CLI — `gh release create "$TAG" --verify-tag --generate-notes` —
  rather than a third-party release action, matching the repo's
  minimal-third-party posture (`delete-merged-branches.yml` uses raw `gh api`
  the same way). A tag with a pre-release suffix (`v1.2.0-beta.1`) publishes
  with `--prerelease`; a plain semver tag is marked `--latest`. Notes are
  auto-generated from the PRs/commits since the previous tag.
- Top-level `permissions: {}` with job-scoped grants, `timeout-minutes` on
  both jobs, and everything pinned by SHA — consistent with the existing
  workflows.

## 3. Non-goals

- Refactoring `ci.yml` to expose `workflow_call` for job reuse — the test
  job is duplicated instead (documented as "keep in sync"); the refactor can
  follow separately.
- Build artifacts / binaries on the release (QuickDL ships as source; `v1.0.1`
  was source-only too).
- Changelog generation from `CHANGELOG.md` — `--generate-notes` covers it;
  `CHANGELOG.md` remains manually curated.

## 4. Verification

`bun scripts/audit.ts --skip-memory` exit 0; `pytest tests/ -q` 111 passed
locally. Live end-to-end verification lands with the first real tag push
(`v1.0.2`+) after this workflow reaches `main` — a `push` tag event executes
the workflow file **on the tagged commit**, so tags pointing at commits older
than this change will not trigger it (called out in the workflow header).
