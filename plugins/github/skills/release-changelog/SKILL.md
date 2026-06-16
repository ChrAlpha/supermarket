---
name: release-changelog
description: |
  Trigger when the user asks to draft release notes, build a CHANGELOG, summarize "what changed since <tag>", bump a version, or prepare a release for a GitHub repository.
  Do NOT trigger for generic "what is new lately" small talk, for onboarding questions about an unfamiliar repo (use repo-onboarding), or for issue grooming requests (use issue-triage).
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - github
    - release
    - changelog
    - semver
  references:
    - url: https://github.com/mturac/changelog-forge
      license: MIT
      note: conventional-commits parser + semver bump heuristic
    - url: https://github.com/Dimillian/Skills/tree/main/app-store-changelog
      license: MIT
      note: user-facing release-notes 3-section split (New / Improved / Fixed)
---

# Release Changelog

Draft a CHANGELOG entry and a recommended semver bump for a GitHub repository by walking the commits and merged pull requests since the last tag. Produce both a developer-facing CHANGELOG block and a user-facing release-notes block. Only publish a GitHub release when the user explicitly authorizes it.

## Inputs

Resolve these before calling any tool:

- `owner` and `repo` — required; ask the user if unclear.
- `from` — the previous tag. Default: latest tag returned by `list_tags`. User may override with `--from vX.Y.Z`.
- `to` — defaults to `main` (or the user-specified branch / `HEAD`).
- `publish` — defaults to `false`. Only flip to `true` after the approval guard below.

## Step 1: Anchor the range

Fetch the most recent tag to anchor "from".

```
list_tags
  owner: <owner>
  repo: <repo>
  per_page: 2
```

If the user supplied `--from`, use that tag string instead of the API result. If the repo has no tags, treat the first commit on the default branch as the anchor and note in the output that this is the first release.

Pull the current release for context so the new notes match tone and structure.

```
get_latest_release
  owner: <owner>
  repo: <repo>
```

## Step 2: Collect history

Pull commits since the anchor tag's commit date.

```
list_commits
  owner: <owner>
  repo: <repo>
  sha: main
  since: <anchor_tag_commit_date_iso8601>
```

Pull merged pull requests over the same window. PR titles are usually cleaner than raw commit subjects on squash-merge repos.

```
list_pull_requests
  owner: <owner>
  repo: <repo>
  state: closed
  base: main
  sort: updated
  direction: desc
```

Filter the PR list locally to entries with `merged_at >= anchor_tag_commit_date`. Prefer PR titles for the rendered output; fall back to commit subjects when no PR is associated.

## Step 3: Parse Conventional Commits

Classify every commit subject and PR title with this regex:

```
^(feat|fix|perf|refactor|docs|test|build|ci|chore|revert|style)(\([^)]+\))?(!)?:\s*(.+)$
```

For each match capture: `type`, `scope` (optional), `breaking` flag, `subject`. A change is breaking if the `!` is present in the header OR the commit body contains `BREAKING CHANGE:`. Entries that do not match the regex go into an `other` bucket and are kept only for the developer CHANGELOG.

## Step 4: Compute the semver bump

Apply this heuristic against the parsed set:

- Any breaking change -> **major**
- Else any `feat` -> **minor**
- Else only `fix` or `perf` -> **patch**
- Else (chore/docs/test/ci only) -> **no bump**, surface a note instead of a new version

Derive `<new_version>` from the previous tag plus the bump. Strip a leading `v` before bumping and re-add it when rendering the tag name if the previous tag used that prefix.

## Step 5: Render the developer CHANGELOG

Emit a Markdown block headed by `## v<new_version> - <YYYY-MM-DD>`, grouped in this order: Breaking Changes, Features, Fixes, Performance, Refactors, Docs, Build, CI, Chore, Other. Skip empty groups. Each line: `- <scope>: <subject> (<short_sha>)`. Use the seven-character commit SHA. Omit the parenthetical when the entry came from a PR title rather than a single commit; use the PR number with `(#1234)` instead.

## Step 6: Render the user-facing release notes

Distill the same data into three sections aimed at end users, 5-10 bullets total:

- **New** — user-visible features (`feat` entries, benefit-focused phrasing).
- **Improved** — perf, refactor, and notable internal changes that ship a quality win.
- **Fixed** — `fix` entries the user is likely to notice.

Rewrite each bullet from the commit/PR subject into a benefit. Drop scopes and SHAs from this section. Prepend a one-line summary if there is a headline change.

Return both blocks to the user in a single message: developer CHANGELOG first, then user-facing notes, then the recommended bump and tag name.

## Step 7: Approval guard before publishing

Do not call `create_release` unless the user has explicitly asked to publish (e.g. "publish it", "cut the release", "yes ship"). Even then, echo the proposed tag name and full notes back and ask for confirmation:

> Publishing release v<new_version> with these notes. Confirm? (yes/no)

Wait for an affirmative reply. On anything other than an explicit yes, stop and report that the release was not published.

## Step 8: Publish (only on confirmation)

```
create_release
  owner: <owner>
  repo: <repo>
  tag_name: v<new_version>
  name: v<new_version>
  body: <rendered_user_facing_notes>
```

Use the user-facing notes for `body` unless the user asked for the developer CHANGELOG instead. After the call returns, report the new release URL.

## Out of scope

- Editing release artifacts, uploading binaries, or signing tags.
- Generating multi-repo release dashboards.
- Backfilling changelogs for arbitrary historical ranges beyond the latest tag without explicit `--from`.
