---
name: content-extract
description: |
  Trigger when the user shares a Google Doc, Sheet, or Slides link (or a Drive
  file id) and asks to summarize it, extract action items, pull key points,
  identify decisions, or answer "what does this say". Also trigger when the
  user pastes a Drive URL with no question and clearly wants a digest.
  Do NOT trigger when the user is trying to locate a document they have not
  opened yet (use doc-finder for search/discovery). Do NOT trigger for
  editing, commenting on, or sharing the file. Do NOT trigger for non-Drive
  URLs (web pages, Notion, GitHub).
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags: [google-drive, summarization, extraction, productivity]
  references: []
---

# Content Extract

Read a single Google Drive document and return a structured digest. The
output must be faithful to what the document actually contains. Do not
invent action items, owners, or due dates.

## When to use

- User shares a Drive URL plus a request like "summarize this", "what does
  this cover", "give me the action items", "what did we decide".
- User pastes a file id and asks for a digest.
- Follow-up where you already located a file with doc-finder and now need
  to read it.

## Inputs you need

- A Drive `file_id`. Accept any of:
  - Bare id (e.g. `1A2B3C...`).
  - Doc URL `https://docs.google.com/document/d/<file_id>/edit`.
  - Sheet URL `https://docs.google.com/spreadsheets/d/<file_id>/...`.
  - Slides URL `https://docs.google.com/presentation/d/<file_id>/...`.
  - Drive file URL `https://drive.google.com/file/d/<file_id>/view`.

If the user gave a URL, parse `file_id` from the `/d/<id>/` segment. Do not
ask the user to repaste; only ask if no id can be resolved.

## Procedure

### 1. Resolve the file id

Extract `file_id` from the URL or accept the bare id. If the input is
ambiguous (multiple URLs, mixed text), confirm which one to read before
calling tools.

### 2. Read the full content

```
drive_read_file_content
  file_id: <resolved id>
```

This auto-exports Docs to text, Sheets to CSV-like rows, and Slides to
plain text per slide. If the call fails with a permission error, stop and
tell the user the file is not accessible to this connection.

### 3. (Optional) Fetch authorship context

Only call this when the user asked "who wrote this", "who owns this", or
the digest needs an author attribution line. Skip it otherwise to save
round trips.

```
drive_get_file_metadata
  file_id: <resolved id>
```

### 4. Render the digest

Produce exactly these sections, in this order. Omit a section only if it
has zero content; do not pad with filler.

- **What it is** - one line: file type (Doc / Sheet / Slides), title, and
  author if metadata was fetched. Example: `Doc "Q3 Launch Plan" by
  alice@example.com`.
- **Key points** - 3 to 7 bullets capturing the substantive claims,
  decisions, or data. Quote sparingly; paraphrase faithfully.
- **Action items** - a to-do list. Include an item ONLY if the source
  contains an explicit marker: `TODO`, `Action:`, `Owner:`, `Assignee:`,
  a checkbox, or a dated commitment line. Format each as
  `- [ ] <task> - owner: <name or unassigned> - due: <date or none>`.
  If no such markers exist, write "None found" and stop.
- **References** - links to other docs or external URLs cited inside the
  source. List the raw URL plus a short label. Omit duplicates.
- **My open questions** - 3 to 5 questions the document raised but did
  not answer, framed as things the user might want to follow up on.
  Prefix the section with "(agent-generated, not from the source)".

## Hard rules

- Never fabricate action items. Absence of `TODO`/`Action:`/`Owner:`
  markers means the Action items section is "None found".
- Never invent owners or due dates. If a TODO has no owner in the text,
  write `owner: unassigned`. If no date, write `due: none`.
- Never invent references. Only list URLs that literally appear in the
  source text.
- Do not summarize more than one file per invocation. If the user pastes
  multiple URLs, ask which one to start with.
- Do not modify the file. This skill is read-only.
- If the document is empty or `drive_read_file_content` returns no text,
  say so explicitly and do not render empty sections.

## Out of scope

- Searching or listing files - use the doc-finder skill.
- Editing, commenting, sharing, or changing permissions on the file.
- Cross-document synthesis or comparing multiple files in one pass.
