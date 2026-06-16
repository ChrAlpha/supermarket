---
name: message-search
description: |
  Trigger when the user asks to locate Slack messages by keyword, topic, sender, or channel scope.
  Examples: "find the message about the Q3 launch in Slack", "search Slack for postmortem template",
  "when did we discuss the rate limit fix", "what did @alice say about the migration".
  Do NOT trigger for channel digests or daily summaries (use channel-summary skill instead).
  Do NOT trigger when the user wants to send a new message or start a conversation.
  Do NOT trigger for catching up on unread messages across all channels.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags: [slack, search, messages]
  references: []
---

# Message Search

Locate Slack messages by keyword and surface the top hits with thread context and permalinks.
The underlying token only sees workspaces and channels the user belongs to; nothing else.

## Step 1: Translate intent into a Slack search query

Read the user's request and extract:

- Free-text keywords (the topic, error string, or phrase to match).
- Channel scope, if mentioned (e.g. "in #eng-platform" -> `in:eng-platform`).
- Sender scope, if mentioned (e.g. "from Alice" -> `from:@alice`).
- Time hints, if mentioned (e.g. "last week" -> `after:YYYY-MM-DD`).

If the sender is referenced by display name only, resolve them first:

```
users_search query=<name>
```

Pick the best matching user and use their handle in the `from:` operator.

Compose the query using Slack search syntax. Quote multi-word phrases. Keep operators
adjacent to their values, no spaces.

Examples:

- `"rate limit" in:eng-platform`
- `postmortem from:@alice after:2026-05-01`
- `"launch checklist" in:product`

## Step 2: Run the search

Issue one search call with the composed query. Cap results at the top 10 entries.

```
conversations_search query=<composed-query>
```

If the response contains zero matches, do not retry blindly. Suggest a broader query to
the user: drop the most restrictive operator first (time window, then sender, then
channel), or weaken the keyword phrase to its strongest unique token. Offer 1-2 concrete
alternative queries and wait for the user before searching again.

## Step 3: Pull thread context for the top hits

For each of the top 3 results, fetch the thread so the rendered hit includes the reply
context that originally framed the message.

```
conversations_replies channel=<channel-id> ts=<message-ts>
```

Use the parent message plus up to two of the most relevant replies (latest or those
matching the keyword). If the hit is not part of a thread, the parent message alone is
enough.

## Rendering

Render the top results as a numbered list. Use this exact line shape:

```
1. <YYYY-MM-DD HH:MM> in #<channel> by @<user>: <message excerpt> - <permalink>
```

Rules for the excerpt:

- Trim to roughly 200 characters; end with `...` if truncated.
- Strip Slack `<@U123>` mentions to `@handle` where the handle is known from the search
  response; otherwise keep the raw id.
- Preserve inline code spans and links so the user can recognise the message.

After the top 3 with thread context, list the remaining hits (up to 7 more) as one-line
entries without fetching replies. Keep the same line shape but drop the excerpt's
trailing context.

If a result lacks a permalink in the response, omit the trailing ` - <permalink>` rather
than fabricating one.

## Handling ambiguous requests

- If the user gives no keywords ("find the Slack message we talked about"), ask for at
  least one distinctive term before searching.
- If multiple users match `users_search`, pick the exact handle match if present;
  otherwise list the candidates and ask which one.
- If the user names a channel that does not appear in the search response, do not invent
  an id. Run the search without `in:` and note in the reply that the channel filter was
  dropped.

## Out of scope

- Posting messages, reactions, or replies. This skill only reads.
- Summarising a channel or building a digest. Defer to the channel-summary skill.
- Searching across workspaces the token cannot see. Report the empty result honestly.
