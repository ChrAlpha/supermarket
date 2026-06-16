---
name: linear-triage
description: |
  Trigger when the user asks to triage Linear issues, go through their Linear
  inbox, sort untriaged issues for a team, review what is unsorted, or clean
  up the backlog. Typical phrases: "triage Linear", "go through my Linear
  inbox", "open Linear issues for team X", "what is unsorted in Linear".

  Do NOT trigger when the user is actively developing against a specific
  Linear issue, asking to create a single issue, requesting a status report,
  or working inside a cycle planning conversation. Those flows belong to
  normal coding or project planning, not triage.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - linear
    - triage
    - issue-tracking
    - workflow
  references: []
---

# Linear Triage

Walk untriaged Linear issues one team at a time. For each issue, classify
intent, detect duplicates, pick an owner, apply labels and priority in a
single update, then leave a short triage comment so the audit trail is
visible to the rest of the team.

## 1. Scope the triage run

Confirm which team to triage. If the user did not name one, list teams and
ask which one to scope to.

```
list_teams
```

Hold the chosen team `id` for every later call. Do not assume a default.

## 2. Fetch the untriaged queue

Pull issues that are unstarted and have no triage priority yet. Cap the
batch at 30 so the run stays reviewable.

```
list_issues filter={teamId: <team>, state: unstarted, triagePriority: null} first=30
```

If the queue is empty, stop and report that there is nothing to triage.
Cache labels and team members up front; both are small and reused per issue.

```
list_labels teamId=<team>
list_users teamId=<team>
```

## 3. Read each issue and classify

Fetch the full body plus comments so you do not triage off the title alone.

```
get_issue id=<issue-id>
```

Place the issue into exactly one bucket:

- bug: regression, broken behavior, error, or crash report
- feature: net-new capability or enhancement request
- question: support, clarification, no code change implied
- chore: docs, refactor, dependency bump, cleanup, internal tooling

If intents mix, pick the dominant one and note the secondary in the comment.

## 4. Detect duplicates

Search for prior issues using the most distinctive 3-6 words from the title.

```
search_issues query=<title keywords>
```

If a strong duplicate exists, do not archive or close it. Record the
duplicate target so the triage comment can link to it.

## 5. Pick an owner

Prefer, in order: existing assignee on the issue, a user named in body or
comments who owns the area, a team member whose recent work overlaps the
bucket. Resolve names via the cached `list_users` result. If no signal
points to a specific owner, leave the issue unassigned.

## 6. Echo the plan and wait for confirmation

Before any write, summarize the planned changes for the whole batch:

```
About to triage <N> issues with these labels and assignees. Confirm?
- LIN-123 bug -> @alice, label: backend, priority: 2
- LIN-124 feature -> unassigned, label: ux, priority: 3
- LIN-125 duplicate of LIN-090 -> @bob, label: backend, priority: 4
```

Do not proceed without an explicit confirmation. Never batch-write silently.

## 7. Apply one atomic update per issue

On confirmation, write each issue exactly once. Bundle labels, assignee,
and priority into the same call so partial states do not leak.

```
update_issue id=<issue-id> labelIds=[<label-ids>] assigneeId=<user-id> priority=<1-4>
```

Priority guidance:

- 1 urgent: production-affecting bug with no workaround
- 2 high: bug blocking a feature or a committed deliverable
- 3 medium: default for features and well-scoped chores
- 4 low: nice-to-have, question, or speculative request

## 8. Leave a triage comment

For every issue touched, post a 2-3 sentence comment naming the bucket,
the owner, and the next concrete step. For duplicates, link the canonical
issue instead of archiving.

```
add_comment issueId=<issue-id> body="Triaged as <bucket>. Routed to @<owner> for <next step>. Tracking under LIN-<canonical> if duplicate."
```

The comment is the durable record of the triage decision; future readers
should be able to reconstruct your reasoning from it alone.

## Failure handling

- If `update_issue` rejects a label or assignee id, skip that issue, report
  the failure in the run summary, and continue with the rest.
- If `search_issues` returns more than a handful of plausible duplicates,
  list the top candidates in the triage comment and let the owner decide.
- If the user revokes confirmation mid-run, stop writing immediately and
  report which issues were already updated.

## Out of scope

- Closing, archiving, or deleting issues. Linear soft-archives via state
  changes; that decision belongs to the owner, not to triage.
- Editing issue titles or bodies. Triage routes work; it does not rewrite it.
- Project, milestone, initiative, cycle, or customer management. Use the
  matching Linear flows directly when those are the target.
