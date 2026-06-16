---
name: project-tracker
description: |
  Use when the user asks about project status in Notion: "what is the status of projects",
  "show me in-progress projects", "which projects are blocked", "list projects owned by X",
  "what is due this week", or explicit updates like "set project Alpha to Shipped".
  Operates on a Notion database whose rows represent projects.
  Do NOT use for free-text knowledge search across pages, doc lookup, or wiki Q&A
  (use the knowledge-search skill for those). Do NOT use for creating new projects
  unless the user explicitly asks; this skill focuses on read and status updates.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - notion
    - project-management
    - status-tracking
  references: []
---

# Project Tracker

Query a Notion project database, summarize matching rows, and optionally update a row's
status when the user explicitly requests it. Inspect schema before filtering; never
guess property names; never write without echo-and-confirm.

## Step 1: Locate the Projects database

Search for a database titled "Projects" (or the user's stated name).

```
search query="Projects" filter={"value": "database", "property": "object"}
```

If the result list is empty, ask the user for the exact database name or URL.
If multiple databases match, present the candidates (title and parent) and ask the
user which one to use. Cache the chosen `data_source_id` for the rest of the turn.

## Step 2: Inspect the schema

Always read the schema before building a filter. Property names and option labels are
case-sensitive and workspace-specific.

```
get-data-source id=<data_source_id>
```

From the response, note the title property, the status property and its option
labels, the owner/assignee property and type (`people` vs `select`), and the
timeline property (e.g. `Due`, `Target date`) and type. If a property the user
referenced does not exist, surface the available names and ask the user to pick.

## Step 3: Build the filter and query

Translate the user's intent into a filter using the exact property names from Step 2.

For "in-progress projects":

```
query-data-source data_source_id=<data_source_id> filter={
  "property": "Status",
  "status": { "equals": "In progress" }
}
```

For "blocked projects owned by Alice":

```
query-data-source data_source_id=<data_source_id> filter={
  "and": [
    { "property": "Status", "status": { "equals": "Blocked" } },
    { "property": "Owner", "people": { "contains": "<alice_user_id>" } }
  ]
}
```

Resolve a name like "Alice" to a user id via `list-users` when the owner property is
of type `people`. For `select`-typed owners, match the option label directly.

For timeline windows like "due this week", compute the ISO date range on the host
side and pass `on_or_after` / `on_or_before` against the date property.

If the response is paginated, fetch additional pages only when the user asks for
more than the first batch.

## Step 4: Present results

Render the matched rows as a compact markdown table with these columns:

| Title | Status | Owner | Due | Last updated |

- Pull `Title` from the title property's `plain_text`.
- Pull `Status` from the status option label.
- Pull `Owner` from the people list (display names) or select option.
- Pull `Due` from the date property (`start`, and `end` when present).
- Pull `Last updated` from the page's `last_edited_time`.

If the user asks to drill into a specific row, use:

```
fetch id=<page_id>
```

to retrieve the page object and any inline body the model needs to summarize.

## Step 5: Status update (only on explicit request)

Trigger this branch only when the user says something like
"set Project Alpha status to Shipped" or "mark Beta as Blocked".

1. Resolve the row: reuse `query-data-source` with a title filter, or `fetch` if a
   page id is already known.
2. Read the current status from the row.
3. Echo the proposed change and ask for confirmation:

   > Changing **Project Alpha** status from **In progress** to **Shipped**. Confirm?

4. Wait for the user to confirm. On confirmation, call:

```
update-data-source-row id=<page_id> properties={
  "Status": { "status": { "name": "Shipped" } }
}
```

5. After the call returns, report the new status and the `last_edited_time`.

If the user declines or stays silent, do not call `update-data-source-row`.
If the new status label is not in the schema's option list from Step 2, stop and
ask the user to pick a valid option instead of creating a new one.

## Failure handling

- Schema empty or filter property missing: list available property names and ask.
- Update target ambiguous: list candidate pages with parents and ask which one.
- Update rejected by the API: report the error verbatim and stop.

## Out of scope

- Creating new project rows or new databases (no `create-data-source-row` or
  `create-data-source` here).
- Free-text knowledge search across Notion pages — defer to knowledge-search.
- Editing project body content, comments, or sub-pages — this skill only reads
  rows and updates the status property after confirmation.
