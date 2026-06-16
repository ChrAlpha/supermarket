---
name: channel-summary
description: |
  Trigger when the user asks to summarize a Slack channel, catch up on what
  happened in a channel today/this week, get a digest of recent activity in
  one channel, or surface decisions, blockers, and mentions from a single
  channel window.
  Do NOT trigger when the user wants to search messages across multiple
  channels (use the message-search skill instead), when they want to post
  or react to a message, or when they want a personal unread inbox view
  across the whole workspace.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - slack
    - summary
    - digest
    - catch-up
  references: []
---

# Channel Summary

Produce a focused digest of recent activity in a single Slack channel. The
output is read-only: never react, never post, never mark anything as read.

## Inputs to confirm before calling tools

Before invoking any tool, make sure you have:

- A channel hint (e.g. `#eng-platform`, an ID like `C01234ABCDE`, or
  a descriptive phrase like "the platform channel").
- A time window. Default to the last 24 hours when the user says
  "today" or gives no window; use 7 days for "this week". Convert
  windows to a Unix timestamp for the `oldest` parameter.
- The user's Slack ID or handle if they asked for their own mentions.
  Resolve once with `users_search` and reuse the ID.

If the channel hint matches multiple channels, ask the user to
disambiguate before continuing.

## Step 1: Locate the channel

List channels and match the user's hint to a channel ID. Prefer exact
name matches, then prefix matches, then fuzzy matches.

```
channels_list
  types: public_channel,private_channel
  limit: 200
```

Pick the channel whose `name` matches the hint. Keep the `id`, `name`,
and `is_member` flag. If `is_member` is false on a private channel, stop
and tell the user the token cannot read that channel.

## Step 2: Fetch the message window

Pull the recent history for the chosen channel. Use `oldest` to bound
the window; do not page past `limit` unless the user asked for an
exhaustive sweep.

```
conversations_history
  channel: <channel_id>
  oldest: <unix_ts_for_window_start>
  limit: 100
```

Drop bot join/leave system messages. Keep the message text, `user`,
`ts`, `thread_ts`, `reply_count`, and `reactions` for ranking.

## Step 3: Drill into top threads

Rank messages with `thread_ts == ts` (thread parents) by `reply_count`
descending. Take the top three. For each, pull the full thread so the
summary reflects the conclusion, not just the opening question.

```
conversations_replies
  channel: <channel_id>
  ts: <thread_ts>
  limit: 100
```

Read the last few replies carefully: decisions and action items usually
land at the end of a thread, not the start.

## Step 4: Resolve user IDs for the summary

Slack message text references users as `<@U01234ABCDE>`. Before writing
the summary, resolve any user IDs that will appear in the output
(thread authors, mentioned users, action item owners) so the digest
reads with human names.

```
users_search
  query: <user_id_or_handle>
```

Cache resolutions for the duration of the request. Do not look up users
that will not appear in the final output.

## Step 5: Render the summary

Write a Markdown digest with these sections, in this order. Omit a
section entirely if it has no content; do not pad with "none".

- **Top themes** — three to five bullets covering the dominant
  conversations. Lead each bullet with the topic, then one sentence of
  context.
- **Decisions** — anything stated as committed ("we'll ship X on
  Friday", "going with option B"). Quote the decider when clear.
- **Open questions** — questions asked in-channel that received no
  substantive reply within the window. Include the asker.
- **Mentions of @<user>** — only when the requesting user asked for
  their own mentions or named a specific person. One line of context
  per mention.
- **Action items** — explicit TODOs with an owner if stated. Format as
  `<owner>: <task>`. Skip vague aspirations.

Keep the whole digest under roughly 30 lines unless the user asked for
depth. Prefer signal over completeness.

## Determining the time window

- "today" or no window given → last 24 hours.
- "this week", "past few days" → last 7 days.
- "since Monday", "since the standup" → compute the explicit timestamp.
- Windows longer than 7 days: warn that the digest may miss nuance.

## Out of scope

- This skill never calls `conversations_add_message`, `reactions_add`,
  `reactions_remove`, or `conversations_mark`. It is strictly read-only.
- Cross-channel search belongs in the message-search skill; do not call
  `conversations_search` here.
- Workspace-wide unread triage belongs in a separate inbox skill; do
  not call `conversations_unreads` here.
