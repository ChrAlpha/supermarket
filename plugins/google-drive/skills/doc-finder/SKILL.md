---
name: doc-finder
description: |
  Use when the user asks to locate a Google Drive document by topic or keywords,
  e.g. "find the doc about Q3 planning", "where is the onboarding doc on Drive",
  "look up the architecture review in my Google Drive", "search Drive for the
  vendor contract". Also use when the user names a folder context and asks what
  is inside, e.g. "what's in the Marketing/Launch folder".
  Do NOT use when the user wants to CREATE a new document (not supported in v1),
  edit existing content, share or change permissions, or when the user already
  knows the exact file ID and wants its contents read directly (route to
  content-extract instead). Do NOT use for Sheets-specific cell queries or
  Calendar/Gmail lookups.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - google-drive
    - search
    - documents
    - discovery
  references: []
---

# Doc Finder

Find Google Drive files that match a user's topic query, present a ranked short
list with the metadata needed to disambiguate, and hand off to content-extract
when the user picks one. This skill never claims a file contains specific
content based on its title alone; only metadata returned by Drive is asserted.

## Step 1: Refine the query

If the user request is already specific (clear topic phrase, optionally a
recency window or folder), proceed to Step 2. If the request is vague
("find that doc", "the planning thing"), ask one consolidated clarifying
question covering:

- topic keywords (the phrase to match in title or content)
- recency window (e.g. last 7 days, last quarter, any time)
- folder scope, if the user mentioned one (e.g. "in Engineering/")
- file kind, if relevant (Doc, Sheet, Slides, PDF)

Do not stack multiple clarifying turns. One question, then search.

If the user named a folder by path or title, resolve folder context first
via `drive_search_files` with the folder name and `mime_type` set to
`application/vnd.google-apps.folder`, then use the returned folder id with
`drive_get_folder_contents`.

```
drive_search_files
  query: "<folder name>"
  mime_type: "application/vnd.google-apps.folder"
```

```
drive_get_folder_contents
  folder_id: "<resolved folder id>"
```

## Step 2: Search

Issue a single `drive_search_files` call with the refined keywords. Keep the
result count at or below 10. Prefer concise keyword queries over long natural
sentences; Drive's search tokenizes.

```
drive_search_files
  query: "<keywords>"
  mime_type: "<optional filter, e.g. application/vnd.google-apps.document>"
```

If the first call returns zero results, retry once with broader terms
(drop adjectives, keep nouns). If still zero, report no matches and stop.

Common `mime_type` filters:

- `application/vnd.google-apps.document` — Google Docs
- `application/vnd.google-apps.spreadsheet` — Google Sheets
- `application/vnd.google-apps.presentation` — Google Slides
- `application/pdf` — PDF uploads

## Step 3: Present results

Render results as a numbered list, most recently modified first. Each line
must include: title, owner display name, modified date (YYYY-MM-DD), and the
Drive URL. Do not summarize content at this stage.

```
1. <Title> — <Owner> — Modified <YYYY-MM-DD> — <webViewLink>
2. <Title> — <Owner> — Modified <YYYY-MM-DD> — <webViewLink>
```

If two or more results share a similar title, call `drive_get_file_metadata`
on the ambiguous ids to surface distinguishing fields (parent folder, shared
with, size) and add them inline to disambiguate.

```
drive_get_file_metadata
  file_id: "<id>"
```

## Step 4: Hand off

After presenting the list, ask which entry the user wants opened. When the
user picks one, hand off to the content-extract skill with that file id; do
not attempt to read content here. If the user instead asks "what's in the
folder of #2", resolve the parent folder id from metadata and call
`drive_get_folder_contents`.

## Out of scope

- Creating, editing, renaming, moving, or deleting Drive files.
- Sharing changes, permission edits, or comment management.
- Summarizing or quoting file contents (hand off to content-extract).
