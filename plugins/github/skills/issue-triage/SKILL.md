---
name: issue-triage
description: |
  Triage open GitHub issues in a repository: classify into bug/feature/question/chore
  buckets, detect likely duplicates of closed issues, suggest assignees from CODEOWNERS
  or recent commit authors, apply labels, and leave a short triage comment per issue.
  Trigger when the user asks to "triage issues", "go through my inbox", "clean up
  stale issues", "what is open in <repo>", or "review the backlog".

  Do NOT trigger when the user wants to actually fix a specific issue, write a patch,
  or open a pull request. Use the normal coding flow for that. This skill only curates
  the backlog; it does not implement fixes.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - github
    - issues
    - triage
    - backlog
  homepage: https://github.com/github/github-mcp-server
  references: []
---

# Issue Triage

Curate an open-issue backlog one issue at a time. Every issue gets exactly one
`issue_write` and at most one `add_issue_comment` so the user can audit and roll
back any single decision.

## 1. Scope

Confirm the target before fetching anything.

- If the user named `owner/repo`, use it.
- If they said "all my repos" or "my inbox", ask which org/user to scan and loop
  per repo, processing one end-to-end before moving on.
- If unclear, ask once: "Which repository should I triage?"

Also ask for an issue cap if the backlog is large. Default 30.

## 2. Fetch the backlog

```
list_issues owner=<owner> repo=<repo> state=open sort=created direction=desc perPage=<cap>
```

Skip pull requests in the result set. Process oldest-first so stale items
surface in the triage trail.

## 3. Classify into four buckets

Read the body and recent comments before classifying.

```
issue_read method=get owner=<owner> repo=<repo> issue_number=<n>
```

Assign exactly one bucket:

- `bug` — reproducible defect, regression, crash, wrong output
- `feature` — new capability or enhancement request
- `question` — usage help, clarification, "how do I"
- `chore` — docs, refactor, dependency bump, CI, build

If the issue is empty or unintelligible, bucket as `question` and the triage
comment will ask for a repro.

## 4. Duplicate detection

Pull 2-4 distinctive keywords from the title (skip stopwords, error codes are
gold) and search closed issues.

```
search_issues q="repo:<owner>/<repo> <keywords> state:closed" perPage=5
```

A hit counts as a duplicate only when the title or first paragraph clearly maps
to the same problem. Record the closed issue number for step 6.

## 5. Suggest an owner

Try CODEOWNERS first. Resolve the touched path from the issue body (file paths,
stack traces, mentioned modules); fall back to the top-level area if none.

```
get_file_contents owner=<owner> repo=<repo> path=CODEOWNERS
```

If CODEOWNERS has no match, find the most recent author of the touched file.

```
list_commits owner=<owner> repo=<repo> path=<touched-file> perPage=5
```

Pick the most recent non-bot author. If the issue touches no concrete file,
leave the assignee suggestion empty and only label.

## 6. Atomic update (one call per issue)

Combine label, assignee, and optional duplicate-close into a single
`issue_write`. Never split this into multiple mutating calls.

```
issue_write method=update owner=<owner> repo=<repo> issue_number=<n> \
  labels=[<bucket>, ...optional area labels] assignees=[<suggested-owner>]
```

If duplicate detection in step 4 found a match AND the user has confirmed
closure (see Approval guard), extend the same call:

```
issue_write method=update ... state=closed state_reason=duplicate duplicate_of=<closed-issue-number>
```

## 7. Triage comment

Leave one short comment per issue, 2-3 sentences, so the next reviewer sees the
rationale without re-reading the thread.

```
add_issue_comment owner=<owner> repo=<repo> issue_number=<n> body=<summary>
```

Template:

> Triaged as **<bucket>**. Suggested owner: @<handle> (via <CODEOWNERS|recent commits>). Next step: <reproduce | spec | answer | duplicate of #N>.

## 8. Summary report

After the loop, report counts to the user:

- N triaged
- M labelled
- K marked duplicate
- L closed (only those the user approved)

## Approval guard

Any `issue_write` call that includes `state=closed` requires explicit user
confirmation. Echo:

> About to close issue #N as duplicate of #M. Confirm?

Wait for a yes. Default behavior on silence or ambiguity is to leave the issue
open and only apply the `duplicate` label, deferring the close to a human.

## Out of scope

- Writing or proposing patches for any issue (use the standard coding flow).
- Bulk operations: never batch multiple issues into one mutation call.
- Reopening closed issues or editing original issue bodies.
