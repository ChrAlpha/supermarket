---
name: knowledge-search
description: |
  Trigger when the user asks a question whose answer plausibly lives in the
  Notion workspace and they want you to look it up. Examples: "find <topic>
  in Notion", "what does our wiki say about X", "look up <X> in our docs",
  "search our handbook for the on-call rotation policy", or any quoted
  question that reads like a knowledge-base lookup against internal
  documentation.

  Do NOT trigger when the user wants to CREATE or edit a page (use the
  meeting-notes skill for capture work), when they ask for structured rows
  from a known database (use the project-tracker skill for tracker queries),
  or when the question is general world knowledge with no signal that the
  answer should come from the workspace.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - notion
    - knowledge-base
    - search
    - rag
  homepage: https://developers.notion.com/guides/mcp/overview
  references: []
---

# Knowledge Search

Answer the user's question by searching the Notion workspace, reading the
pages that match, and synthesizing a cited answer. The goal is a grounded
reply, not a guess. Every factual claim in the answer must come from a page
you actually fetched in this turn.

## When you receive a question

Decide first whether the question is specific enough to search well. A
search for "the policy" or "that thing from last quarter" will return noise.
If the topic, scope, or recency window is unclear, ask exactly one
clarifying question, then proceed. Do not ping-pong with the user for more
than one round of clarification.

Useful clarifiers to pick from, only when the original prompt is
underspecified:

- Which topic or product area should I scope the search to?
- Roughly when was this written - this quarter, this year, or any time?
- Do you want the canonical doc, or also drafts and meeting notes?

## Step 1 - Refine the query

Translate the user's natural-language question into 3-6 keywords plus any
proper nouns (team name, product name, person name). Drop filler words.
Keep the original question text around - you will need it again at
synthesis time.

If the user mentioned a specific document type ("the runbook", "the RFC"),
include that word in the query. Notion search is keyword-weighted, so
matching the user's own vocabulary is worth more than rephrasing it.

## Step 2 - Search for candidate pages

Run a single `search` call scoped to pages. Ten results is the working
budget; more than that and the next step gets expensive.

```text
search
  query: "<refined keywords>"
  filter: { value: "page", property: "object" }
```

Read the title, parent breadcrumb, and last-edited timestamp from each
result. Pick the top three pages whose titles most directly answer the
question. Prefer pages under a recognizable knowledge space (Handbook,
Engineering, Docs) over loose meeting notes unless the user asked about a
specific meeting.

If zero results look relevant, stop here. Tell the user the workspace did
not surface anything and offer one rephrased query they can run instead.
Do not invent a page.

## Step 3 - Fetch the top pages

For each of the up to three pages you selected, call `fetch` with the page
id from the search result.

```text
fetch
  id: "<page_id from search>"
```

Read the returned content end to end. If a page is a stub that just links
out to child pages, follow one level of children by calling `fetch` on the
referenced child id, but cap total fetches at five for the whole turn -
this skill is for answers, not crawls.

If a single block is very large (long table, code dump) and only part of it
matters, you may inspect it with `view-block` to confirm a specific value
before quoting it.

```text
view-block
  id: "<block_id>"
```

## Step 4 - Synthesize the answer

Write a direct answer to the user's original question in prose, no longer
than the question deserves. Then list the pages you used.

Citations are inline markdown links to the Notion page URL returned by
`fetch`. Format: `[Page Title](page-url)`. Place the citation immediately
after the claim it supports, not in a footer-only list. If two pages
support the same claim, link both.

End with a short "Sources" list repeating each cited page on its own line.
This makes it easy for the user to click through.

### When the pages disagree

If two fetched pages contradict each other, surface the conflict instead of
picking a winner silently. Note which page is newer (use the
last-edited-time from search results) and recommend the user confirm with
the page owner. Use `list-users` only if the user explicitly asks who wrote
or owns a page; do not pull the user list speculatively.

```text
list-users
```

### When nothing is found

Say so plainly: "I searched the workspace for <query> and did not find a
page that answers this." Offer the keywords you tried and ask whether the
content lives under a different name. Do not pad the response with general
knowledge dressed up as a workspace answer.

## Hard rules

- Never cite a page you have not fetched in this turn. A search hit is not
  a citation - the title can be misleading and the body may not contain
  what the user asked about.
- Never summarize a topic without listing the source pages. If your answer
  has no `[Title](url)` links, you are guessing.
- Never paste long verbatim blocks from a page. Quote at most one or two
  sentences when wording matters; otherwise paraphrase and cite.
- Stop at five total `fetch` calls per turn. If five pages did not contain
  the answer, tell the user and stop instead of fanning out further.

## Out of scope

- Creating, editing, or commenting on pages - route to the meeting-notes
  skill or call the relevant MCP tool directly under user instruction.
- Structured queries against a known database (filter by status, owner,
  due date) - route to the project-tracker skill.
- Building a long-running index or cache of the workspace - this skill
  answers one question at a time using live search.
