---
name: sprint-planning
description: |
  Trigger when the user asks to plan the next Linear cycle, fill an upcoming
  sprint, carry over open issues into the next cycle, or asks "what should go
  in cycle N". Trigger on phrases like "plan next sprint", "fill cycle 14",
  "roll over remaining work", or "what's the plan for the next cycle".
  Do NOT trigger when the user already knows the exact issue and just wants
  to move it into a cycle - that is a direct update_issue call. Do NOT
  trigger for retrospectives, status reports, or scoping unscheduled work
  that is not tied to a cycle.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - linear
    - planning
    - cycles
    - sprint
  references: []
---

# Sprint Planning

Plan the next Linear cycle for a team. Assess the current cycle, build a
candidate pool from the backlog, propose a distribution by priority and
capacity, then execute one move per accepted issue after explicit confirmation.

Operate in plan-then-act mode. Never move issues without first presenting a
numbered plan and receiving approval.

## Step 1 - Identify team and cycles

If the team is not already in context, list teams and ask the user which one.

```
list_teams
```

Then enumerate cycles for that team to locate the current and next cycle ids.
Linear returns cycles in chronological order; the active cycle is the one whose
window contains today, and the next cycle is the one immediately following.

```
list_cycles teamId=<team-id>
```

If the next cycle does not yet exist, stop and tell the user a cycle needs to
be created in Linear first. Do not invent a cycle id.

## Step 2 - Assess the current cycle

Pull the active cycle to read its completion percentage, scope, and window.

```
get_cycle id=<current-cycle-id>
```

List the issues still attached to the active cycle and group them by state
(in progress, todo, blocked, done). This produces the carry-over set.

```
list_issues filter={"cycle": "<current-cycle-id>", "team": "<team-id>"}
```

Report: completion %, in-flight count, blocked count, and the names of
candidates that look like rollovers. Flag any issue that has been in progress
for longer than the cycle length as a likely rollover.

## Step 3 - Build the candidate pool

Collect unscheduled backlog work for the team, sorted by priority so high
signal items surface first.

```
list_issues filter={"team": "<team-id>", "state": ["backlog", "unstarted"], "cycle": null} sort=priority
```

Take the top 15 by priority. Combine with rollovers from step 2 to form the
candidate pool. If the pool is smaller than 5 items, say so and ask whether
the user wants to lower the priority threshold.

## Step 4 - Propose distribution

Look up team members so capacity hints are grounded in real assignees.

```
list_users teamId=<team-id>
```

Present the candidate pool as a numbered list. For each item show:

- number
- title (truncated to 80 chars)
- priority label (Urgent / High / Medium / Low / No priority)
- estimate if present
- current assignee, or "unassigned"

Group the list by suggested owner. Use the existing assignee when set;
otherwise propose an owner from `list_users` based on the rough load
implied by the rollover set. State this reasoning in plain prose above
the table - do not bury it in a footnote.

Aim for 5 to 15 items in the proposal. If the team's typical cycle scope
is known from `get_cycle`, calibrate around it; otherwise default to 10.

## Step 5 - Confirm and execute

End the proposal with an explicit approval prompt:

> Proceed with all, or reply with the numbers to apply (e.g. "1,3,5-7")?

Wait for the user's reply. Do not call `update_issue` before approval.

Once approved, echo the final batch summary:

> Adding <N> issues to cycle <next-cycle-name>. Confirm?

After the second confirmation, move each accepted issue into the next cycle
with one call per issue. Do not batch into a single call - Linear's MCP
exposes one issue per `update_issue`.

```
update_issue id=<issue-id> cycleId=<next-cycle-id>
```

Report the result as a short list: which issues moved, and any that failed
(report the error message verbatim, do not retry silently).

## Approval guard

Before any mutation, the plan must be visible in the same response as the
approval prompt. If the user replies with anything other than a clear
acceptance ("yes", "go", "proceed", or an explicit number selection), stop
and ask again. Never interpret silence or hedged language as approval.

## Out of scope

- Creating the next cycle itself - Linear MCP exposes cycle reads only here.
- Editing issue scope, estimates, or assignees - move only, edit separately.
- Deleting or archiving issues - Linear soft-archives and this skill does not
  call any archive tool.
