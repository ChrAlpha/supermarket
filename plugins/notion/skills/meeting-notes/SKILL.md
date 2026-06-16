---
name: meeting-notes
description: |
  Use when the user asks to write up a meeting, create meeting notes, log a
  standup, file a sync summary, or pastes a meeting transcript and asks to
  archive it into Notion as a structured page. Triggers on phrases like
  "write up the meeting", "create meeting notes", "log today's standup",
  "file the sync notes in Notion".

  Do NOT use when the user wants the raw transcript stored verbatim, when
  they want a generic note (use a notes skill instead), when the destination
  is not Notion, or when they only need action items extracted without a
  filed page.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - notion
    - meetings
    - notes
    - productivity
  references: []
---

# Meeting Notes

Capture a meeting as a structured Notion page with attendees, agenda,
discussion summary, decisions, and action items. The output is a curated
summary, not a verbatim transcript.

## Inputs to confirm before writing

Before any tool call, make sure you have:

- Date of the meeting (default to today if unspecified).
- Topic or title fragment.
- Attendee list (names or handles).
- Source material: user-supplied notes, transcript, or bullet dump.

If the user already named a destination page or database, skip the search
step and use that destination directly.

## Step 1 - Identify the destination

Look for an existing "Meetings" parent page or database in the workspace.

```
search query="Meetings"
```

Inspect the results. Prefer a page or data source explicitly titled
"Meetings", "Meeting Notes", or a team-scoped variant the user named. If
two or more strong candidates appear, ask the user which to use and stop
until they answer. If nothing matches, ask the user where to file the
notes - do not invent a parent.

When the candidate is a database, fetch its schema so the row write later
matches its properties.

```
get-data-source data_source_id=<meetings_db_id>
```

## Step 2 - Resolve attendees

Convert attendee names into Notion user mentions when possible.

```
list-users
```

Match by display name or email. For unmatched names, keep them as plain
text in the attendee list. Do not guess user IDs.

## Step 3 - Approval guard

Before creating the page, echo a one-line confirmation:

> Filing notes under `<parent title>`. Confirm?

Wait for the user. Skip this guard only when the user already specified
the destination in their request.

## Step 4 - Create the page

Title format: `<YYYY-MM-DD> - <topic>`.

If the parent is a regular page:

```
create-pages parent_id=<parent_page_id> properties={title: "2026-06-16 - Platform Sync"}
```

If the parent is a Meetings database, create a row instead and map title,
date, and attendees onto the database properties returned by the schema
lookup.

```
create-data-source-row data_source_id=<meetings_db_id> properties={Name: "2026-06-16 - Platform Sync", Date: "2026-06-16", Attendees: [...]}
```

Capture the new `page_id` and `url` from the response for later steps.

## Step 5 - Append the structured body

Append blocks in this order. Send them in one `append-block-children`
call when possible to avoid partial writes.

1. `heading_2` Attendees, followed by `bulleted_list_item` blocks. Each
   item is either a user mention (resolved in step 2) or plain text.
2. `heading_2` Agenda, followed by `bulleted_list_item` blocks - one per
   agenda topic.
3. `heading_2` Discussion. Use `paragraph` blocks per topic, with nested
   `bulleted_list_item` children for sub-points. Summarize - do not paste
   the transcript.
4. `heading_2` Decisions. Use `bulleted_list_item` blocks. Each line is a
   single, concrete decision in past tense.
5. `heading_2` Action Items. Use `to_do` blocks ONLY. Each `to_do`
   includes the action, an assignee mention when known, and a due date.
   When assignee or date is unknown, append the literal text `TBD`.

```
append-block-children block_id=<page_id> children=[
  {type: heading_2, heading_2: {rich_text: [{text: "Attendees"}]}},
  {type: bulleted_list_item, bulleted_list_item: {rich_text: [{mention: {user: {id: "..."}}}]}},
  {type: heading_2, heading_2: {rich_text: [{text: "Agenda"}]}},
  {type: bulleted_list_item, bulleted_list_item: {rich_text: [{text: "Roadmap review"}]}},
  {type: heading_2, heading_2: {rich_text: [{text: "Discussion"}]}},
  {type: paragraph, paragraph: {rich_text: [{text: "Roadmap review: ..."}]}},
  {type: heading_2, heading_2: {rich_text: [{text: "Decisions"}]}},
  {type: bulleted_list_item, bulleted_list_item: {rich_text: [{text: "Shipped Q3 milestone moved to July 1."}]}},
  {type: heading_2, heading_2: {rich_text: [{text: "Action Items"}]}},
  {type: to_do, to_do: {rich_text: [{text: "Draft RFC - "}, {mention: {user: {id: "..."}}}, {text: " - due 2026-06-20"}], checked: false}},
  {type: to_do, to_do: {rich_text: [{text: "Update dashboard - TBD - due TBD"}], checked: false}}
]
```

If the children array exceeds Notion's per-call limit, split into
sequential calls preserving heading-then-body order.

## Step 6 - Confirm to the user

After append succeeds, reply with a single line containing the page URL:

> Meeting notes filed at: `<page_url>`

Do not summarize the meeting again in the chat reply.

## Edge cases

- Transcript only, no decisions: still create the page, but leave the
  Decisions section with a single `bulleted_list_item` reading `None`.
- No action items: include the `heading_2` and a single `to_do` reading
  `No action items - TBD` so the structure stays consistent.
- User asks for an existing page update instead of a new page: use
  `get-page` to confirm the target, then `append-block-children` directly
  on that page. Do not call `create-pages` in that case.

## Out of scope

- Storing verbatim transcripts - this skill writes summaries only.
- Sending meeting recaps over email, chat, or other channels.
- Scheduling follow-up meetings or modifying calendar entries.
