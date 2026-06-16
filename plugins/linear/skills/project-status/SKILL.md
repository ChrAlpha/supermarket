---
name: project-status
description: |
  Use when the user asks for a read-only status report on a Linear project:
  "status of project X", "weekly update for <project>", "where are we on <project>",
  "build a status for stakeholders", "summarize progress on <project>", or
  "what's blocking <project>". Pulls metadata, milestones, issues, and recent
  project updates, then synthesizes a stakeholder-ready narrative.

  Do NOT use when the user wants to WRITE a new project update as the primary
  action (route that to a dedicated update-writing flow that calls
  create_project_update directly). Do NOT use for issue triage, sprint planning,
  or cross-project portfolio rollups. This skill is single-project, read-only by
  default; publishing only happens on explicit user confirmation.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags: [linear, project-management, status-report, reporting]
  references: []
---

# Project Status

Generate a concise, stakeholder-ready status report for one Linear project.
Read-only by default. Only publish back to Linear when the user explicitly says yes.

## Severity emoji set

Use these emojis only, and only inside the rendered report:

- 🟢 on-track
- 🟡 at-risk
- 🔴 off-track / blocked

## Step 1: Scope the project

If the user gave a project ID, skip to Step 2. Otherwise resolve by name.

```
list_projects
```

Filter by case-insensitive substring on `name`. One match: confirm with
"Found **<name>** (`<id>`). Use this one?". Multiple: show up to 5 candidates
with `name`, `state`, `targetDate` and ask the user to pick. Zero: ask for the
project URL or ID. Do not guess.

## Step 2: Pull the data

Run these four reads. They are independent; issue them together when the runtime
supports parallel tool calls.

```
get_project id=<projectId>
```

```
list_milestones projectId=<projectId>
```

```
list_project_updates projectId=<projectId> limit=5
```

```
list_issues filter={project: <projectId>}
```

If `get_project` returns an `initiativeId`, also fetch initiative context for the
headline:

```
list_initiatives
```

Match by `id` locally; do not re-query per initiative.

## Step 3: Synthesize the report

Render the report in Markdown with the sections below. Keep each section tight;
prefer bullets over prose. Do not exceed ~40 lines total.

### Headline

One line plus a short metadata block:

- **Project**: `<name>` (`<id>`)
- **Initiative**: `<initiative.name>` if present, else omit the line
- **Lead**: `<lead.name>` or "unassigned"
- **Target date**: `<targetDate>` or "none"
- **State**: 🟢 / 🟡 / 🔴 derived from `health` (`onTrack` → 🟢, `atRisk` → 🟡,
  `offTrack` → 🔴; missing → omit emoji)
- **Progress**: `<progress>%` from `get_project.progress` if present; else
  compute `completed / total` over `list_issues` where `state.type === "completed"`

### Milestones

From `list_milestones`, group by status:

- **Completed** (`state === "done"`): `<name> — <targetDate>`
- **In flight** (`state === "inProgress"` or today is between `startedAt` and
  `targetDate`): `<name> — due <targetDate>`
- **Upcoming** (future `targetDate`): next 3 only

If none, write `_No milestones defined._` and move on.

### Recent updates

Summarize each of the 5 most recent `list_project_updates` entries as:

```
<createdAt YYYY-MM-DD> — <user.name>: <first sentence of body, ≤120 chars>
```

If fewer than 5 exist, render what you have. If zero, write
`_No project updates posted yet._`

### Risks and blockers

From `list_issues`, surface issues that are:

- `priority === 1` (Urgent), AND `state.type !== "completed"`, OR
- carry a label whose name matches `/blocked/i`, OR
- have `dueDate` in the past AND `state.type !== "completed"`

Render up to 8, sorted by priority then dueDate. Each line:

```
🔴 <identifier> <title> — <assignee.name or "unassigned"> — <state.name>
```

If none match, write `🟢 _No urgent or blocked issues._`

### Next two weeks focus

From `list_issues`, take items where `cycle.startsAt <= today + 14d` and
`state.type` is `started` or `unstarted`. Group by `assignee.name`; list up to
3 issues per assignee as `<identifier> <title>`. If the project does not use
cycles, fall back to issues with `dueDate` in the next 14 days.

## Step 4: Present and offer to publish

Show the rendered report to the user, then ask exactly:

> "Want me to post this as a project update on Linear? (yes/no)"

Only on an explicit affirmative ("yes", "post it", "publish", "go ahead"):

```
create_project_update projectId=<projectId> body=<rendered status>
```

On any other response, including silence or "later", do nothing further. Do not
re-prompt.

## Out of scope

- Editing or archiving issues, projects, milestones, or updates.
- Cross-project portfolio rollups; this skill reports on one project per run.
- Writing a fresh project update from scratch without first pulling status data.
