---
name: pr-review
description: |
  Trigger when the user asks to review, audit, or critique a specific GitHub pull request, says "review this PR", "look at PR #N", "audit the change", or pastes a github.com/<owner>/<repo>/pull/<number> URL in a review-shaped request.
  Do NOT trigger when the user is drafting their own commit or PR description, asking for help writing new code, asking what changed recently in a repo (use repo-onboarding), or triaging an issue (use issue-triage).
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - github
    - code-review
    - pull-request
  references:
    - url: https://github.com/schuettc/codex-reviewer
      license: MIT
      note: 5-step skeleton and binary severity verdict tri-state
    - url: https://github.com/awesome-skills/code-review-skill
      license: MIT
      note: 4-phase time-budgeted review structure and 6-tier severity emoji set
    - url: https://github.com/BrynQ/useful_cursor_rules
      license: MIT
      note: evidence-based anti-fluff rule list
---

# PR Review

Review a GitHub pull request end-to-end: locate it, read full context, run a four-phase analysis, post line-level findings with severity tags, then submit a single final verdict. Use the GitHub MCP `github` connection; all tool names below are exact.

## Step 1 - Find the PR

If the user pasted a `https://github.com/<owner>/<repo>/pull/<number>` URL, parse it directly. Otherwise search:

```
search_pull_requests query="<user keywords> repo:<owner>/<repo> is:pr"
```

Pick the single match whose title and author match the user's request. If more than one plausible match remains, ask the user which number before continuing. Never review a PR you had to guess at.

## Step 2 - Read context

Fetch everything you will need before writing any finding. Run these four calls and keep their output in working memory:

```
pull_request_read method=get owner=<owner> repo=<repo> pullNumber=<n>
pull_request_read method=get_diff owner=<owner> repo=<repo> pullNumber=<n>
pull_request_read method=get_files owner=<owner> repo=<repo> pullNumber=<n>
pull_request_read method=get_reviews owner=<owner> repo=<repo> pullNumber=<n>
```

From `get` extract: title, body, base branch, head branch, linked issue references (`Closes #N`, `Fixes #N`), CI status if present. If the body links an issue, also read it:

```
issue_read method=get owner=<owner> repo=<repo> issueNumber=<n>
```

From `get_reviews` note any prior REQUEST_CHANGES still pending; do not duplicate findings the previous reviewer already raised.

## Step 3 - Pre-flight verification

Before quoting any file in a finding, confirm it exists at the PR head. For each file you plan to cite:

```
get_file_contents owner=<owner> repo=<repo> path=<file> ref=<head_sha>
```

If a file referenced by the diff cannot be fetched (rename collision, submodule, large binary), record the finding as `[blocking] Blocking pending verification` and proceed; do not invent contents.

## Step 4 - Analyze (four phases)

Stay inside these time budgets. Do not skip phases.

### Phase 1 - Context (2-3 minutes)

- Linked issue: does the diff actually close it? Mismatched scope is a `[blocking]`.
- CI status from `get`: red required checks are `[blocking]`.
- Size sanity from `get_files`: if total additions + deletions exceeds 400 lines across unrelated areas, flag `[important]` to split the PR and continue review only on the cohesive portion.

### Phase 2 - High level (5-10 minutes)

Read the diff as a whole before any line. Evaluate:

- Architecture: does this change cross a layer boundary it should not (handler reaching into sqlc, frontend hitting DB directly)?
- Performance: any new N+1 query, sync call inside a loop, unbounded slice growth, blocking call on a hot path?
- Test strategy: are new branches covered? Are tests asserting behavior or just structure? Missing tests for a new public function is `[important]`.

Each high-level concern becomes a single review-summary bullet, not a line comment.

### Phase 3 - Line by line (10-20 minutes)

Walk the diff hunk by hunk. For every concern apply the five-tuple rule below. Categories to scan in this order:

1. Logic - off-by-one, nil deref, wrong operator, swapped args, ignored error returns.
2. Security - secret in diff, unescaped user input in SQL or shell, missing authz check, broadened CORS, weakened TLS.
3. Performance - allocation in a hot loop, missing index for a new WHERE column, sync I/O in goroutine fan-in.
4. Maintainability - dead branch, shadowed variable, public name that leaks an internal concept.
5. Reuse check - before accepting a new helper, search for an existing one:

```
search_code query="<function signature or core string>" repo:<owner>/<repo>
```

If an existing utility covers the same behavior, raise `[important]` and link it; do not let parallel implementations land.

### Phase 4 - Verdict (2-3 minutes)

Apply the tri-state rule:

- Any `[blocking]` finding -> REQUEST_CHANGES.
- No blocking but at least one `[important]` -> COMMENT.
- Only `[nit]`, `[suggestion]`, `[learning]`, `[praise]` -> APPROVE.

## Step 5 - Post the review

Open one pending review, attach every line finding, then submit once. Do not post free-floating comments with `add_issue_comment`; route everything through the pending review so the author sees a single notification.

```
pull_request_review_write method=create owner=<owner> repo=<repo> pullNumber=<n> body=<summary paragraph + high-level bullets from Phase 2>
```

For each line-level finding from Phase 3:

```
add_comment_to_pending_review owner=<owner> repo=<repo> pullNumber=<n> path=<file> line=<n> body=<five-tuple finding>
```

Then submit. See the approval guard below before passing `event=APPROVE`.

```
pull_request_review_write method=submit_pending owner=<owner> repo=<repo> pullNumber=<n> event=APPROVE|COMMENT|REQUEST_CHANGES
```

## Severity tags

Prefix every line comment with exactly one of:

- `[blocking]` - merging this breaks correctness, security, or contract. Must be fixed.
- `[important]` - should be fixed before merge; reviewer will not approve until addressed.
- `[nit]` - style or readability; author may decline.
- `[suggestion]` - alternative approach worth considering; non-binding.
- `[learning]` - context the author may not know; informational only.
- `[praise]` - call out a genuinely good pattern worth repeating.

## Five-tuple finding format

Every line comment, without exception, must contain all five fields:

1. Location - `path/to/file.go:142`
2. Observation - the exact quoted code or diff hunk.
3. Why - the concrete failure mode, not a vibe.
4. Required addition - the diff or check that resolves it.
5. Severity - one tag from the set above.

Banned phrases in any finding or summary: "improves clarity", "cleaner code", "better structure", "good change", "more idiomatic", "feels better". If you cannot name the failure mode, the finding is not ready.

## Approval guard

Before invoking `pull_request_review_write method=submit_pending event=APPROVE`, echo this line in chat and wait for explicit user confirmation:

> Preparing to APPROVE PR #N because: <one-sentence reason per blocker-free category>. Confirm?

Only proceed on an explicit affirmative. `event=COMMENT` and `event=REQUEST_CHANGES` do not need this guard.

## Mandate

The task is NOT complete until `pull_request_review_write method=submit_pending` executes and returns a review ID. A drafted pending review with attached comments but no submission is a failed run; submit it or explicitly tell the user why you stopped.

## Out of scope

- Writing the fix patch for the author. Surface the required addition in the comment; do not push commits.
- Merging or closing the PR. `merge_pull_request` is not used by this skill.
- Re-reviewing prior rounds. Skim `get_reviews` to avoid duplicates, but do not relitigate resolved threads.
