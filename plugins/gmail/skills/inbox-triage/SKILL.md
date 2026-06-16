---
name: inbox-triage
description: |
  Trigger when the user asks to "triage my inbox", "go through my emails",
  "what needs my attention", "what's in my inbox", "scan unread mail", or
  otherwise wants a structured overview of recent Gmail messages with
  urgency classification and label suggestions.
  Do NOT trigger when the user wants to reply to a specific email, compose
  a new message, search for a single thread, or send anything. Route those
  requests to the draft-reply skill or a search-specific flow.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - gmail
    - email
    - triage
    - inbox
  references: []
---

# Inbox Triage

Walk the user through a four-step inbox triage: fetch a recent batch, classify
each message by urgency, propose label changes, and apply them only after the
user confirms. This skill never sends mail, never archives without consent, and
never drafts replies inline. When the user wants to actually answer a message,
hand off to the draft-reply skill.

## Severity vocabulary

Use these five buckets verbatim when classifying messages:

- urgent-reply: time-sensitive, blocks someone, deadline within 24h
- needs-reply: requires a human answer but not urgent
- FYI: informational, no response expected
- promotional: marketing, newsletters, transactional offers
- archive-candidate: receipts, notifications, automated noise

## Step 1 — Pull a batch

Default to the last seven days of inbox mail, capped at 30 messages. Honor
explicit user overrides (different window, larger cap, label filter).

```
list_emails
  q: "in:inbox newer_than:7d"
  max_results: 30
```

If the user asks for unread only, switch the query to `in:inbox is:unread
newer_than:7d`. If they name a label, append `label:"<name>"`. Never silently
expand the window beyond what was requested.

When the batch lands, summarize counts up front: total fetched, oldest message
timestamp, newest message timestamp. This anchors the user before details.

## Step 2 — Classify each email

For every message in the batch, derive a bucket from the subject, sender, and
snippet returned by `list_emails`. If the snippet is too thin to decide, pull
the body for that one message:

```
get_email
  id: <message_id>
```

Do not call `get_email` for every item — it is a fallback for ambiguous cases.
Calendar invites, password resets, and CI failures count as urgent-reply only
when the deadline falls inside the next 24 hours; otherwise they are FYI.

Render the classification as a compact table the user can scan, one row per
message: sender, subject (truncated to ~60 chars), bucket, one-line reason.

## Step 3 — Suggest labels

Fetch the user's existing label set so suggestions reuse what they already
have. Do not invent new labels unless the user asks for one.

```
list_labels
```

Match buckets to labels with this default mapping, overriding when an obvious
existing label fits better:

- urgent-reply, needs-reply: suggest a workflow label such as `Followup` or
  `Action` if one exists; otherwise leave label unchanged and flag for reply
- FYI: suggest a topic label inferred from sender domain (e.g. `Vendor`,
  `Customer`, `Team`)
- promotional: suggest `Promotions` or `Newsletters` if present
- archive-candidate: suggest `Receipts` or `Notifications` if present

Present the plan as one line per message, e.g. `Email "Q3 contract renewal"
from acme.com: needs-reply, suggest label 'Customer'`. Group messages that
share a target label so the user can approve them as a batch.

Never propose removing the `INBOX` label in this step. Archiving is a separate
opt-in described under Step 4.

## Step 4 — Atomic apply

Wait for explicit confirmation before any mutation. Acceptable confirmations:
"yes", "apply", "go ahead", "do it", or an edited plan the user pastes back.
Anything else — including silence — means do nothing.

On confirmation, apply labels in batches grouped by target label so each call
mutates many messages at once:

```
modify_labels
  msg_ids: [<id_1>, <id_2>, ...]
  add_label_ids: [<label_id>]
  remove_label_ids: []
```

If the user separately opted into archiving for the archive-candidate bucket,
issue a second call removing `INBOX`:

```
modify_labels
  msg_ids: [<archive_id_1>, ...]
  add_label_ids: []
  remove_label_ids: [INBOX]
```

After all calls succeed, echo a single closing line:
`Applied labels to <N> emails. <M> identified as needing a reply: do you want
drafts? (yes/no)`. If the user answers yes, hand each reply candidate to the
draft-reply skill one at a time; do not draft anything from inside this skill.

## Error handling

If `list_emails` returns zero results, report the empty inbox and stop — do
not loop with a wider query unless the user asks. If `modify_labels` fails for
a batch, report which message ids failed and continue with the remaining
batches; do not retry silently. Treat partial success as the final state and
surface it to the user.

## Out of scope

- Drafting, editing, or sending replies (use draft-reply)
- Deleting messages or threads
- Auto-archiving without explicit user opt-in for the archive-candidate bucket
