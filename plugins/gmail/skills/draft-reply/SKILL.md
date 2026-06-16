---
name: draft-reply
description: |
  Trigger when the user asks to draft a reply to an email, compose a response
  to a thread, or write a new email in Gmail. Keywords: "draft a reply to",
  "compose an email to", "respond to that thread", "write back to", "prepare
  a reply for". Use whenever the user wants email content prepared and filed
  in Gmail Drafts for their later review.

  Do NOT trigger when the user wants to send an email immediately. This plugin
  runs in draft-only mode and cannot send. If the user asks to send, explain
  that they must open Gmail and send the draft manually. Also do not trigger
  for non-Gmail mail systems or for bulk mailing tasks.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags: [gmail, email, draft, reply]
  references: []
---

# Draft Reply

Draft a reply (or a fresh email) in Gmail and file it under Drafts. The user
reviews and sends from the Gmail UI. This skill never sends mail: the plugin
runs with `GMAIL_ALLOW_SEND=false`, so `send_email` and `send_draft` are not
available. If the user asks to send, tell them to open Gmail Drafts and send
manually.

## 4-step workflow

### 1. Locate the target thread

If the user supplied a thread id or message id, skip to step 2. Otherwise
search by sender, subject, or recent keywords.

```
search_emails query="from:alice@example.com subject:invoice"
```

Use Gmail search operators (`from:`, `subject:`, `newer_than:7d`,
`is:unread`, `has:attachment`). If multiple candidates match, ask the user
which one to reply to before continuing. For label-scoped browsing, list:

```
list_emails query="is:unread label:inbox" maxResults=10
```

### 2. Read the full thread

Pull the entire thread so the draft can match tone and address open questions.

```
get_thread id=<thread_id>
```

Extract:

- Original subject line (reuse for the reply unless the user wants a new one).
- The last five messages, in order, including sender names.
- The message id of the most recent message from the counterparty -- this is
  `reply_to_message_id` for step 4.
- Any explicit questions, asks, deadlines, or numbered points raised.

If a single message holds the context (e.g. user pasted a message id), use:

```
get_email id=<message_id>
```

### 3. Compose the reply

Match the language, register, greeting style, and sign-off of the thread.
Mirror existing terminology rather than introducing synonyms.

Content checklist:

- Acknowledge the most recent message in one sentence.
- Address every concrete ask or question raised by the counterparty.
- State next steps or commitments explicitly, with dates where relevant.
- If thread context is thin, include one or two clarifying questions in the
  draft rather than inventing facts.

When uncertain about a number, date, or decision the user did not supply,
leave a bracketed placeholder like `[confirm amount]` for them to fill in.

### 4. File the draft

Create the draft with `reply_to_message_id` set so Gmail threads it under the
original conversation. Reuse the thread subject with a `Re:` prefix unless
the user requested a new subject.

```
create_draft \
  to=["alice@example.com"] \
  cc=[] \
  subject="Re: Invoice #4421" \
  body="<composed reply>" \
  reply_to_message_id="<latest_inbound_message_id>"
```

Confirm to the user with this exact shape:

> Draft filed in Gmail Drafts. Subject: <X>. Open Gmail to review and send.

If the user replies "send it", repeat the hard rule: this plugin cannot
send; the user opens Gmail Drafts and sends there.

## Editing an existing draft

If the user wants to refine a draft you already filed in this session, look
it up and update in place rather than creating a duplicate.

```
list_drafts maxResults=10
update_draft id=<draft_id> subject=<...> body=<...>
```

If the user abandons a draft, remove it cleanly:

```
delete_draft id=<draft_id>
```

## Labels and triage

Use labels only when the user explicitly asks. Look up label ids first.

```
list_labels
modify_labels id=<message_id> addLabelIds=["Label_123"] removeLabelIds=[]
```

## Out of scope

- Sending email. This plugin is draft-only; the user sends from Gmail.
- Bulk mailing, mail merges, or scheduled send. Use a dedicated tool.
- Reading or drafting in non-Gmail mailboxes (Outlook, IMAP, etc.).
