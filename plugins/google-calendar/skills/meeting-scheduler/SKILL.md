---
name: meeting-scheduler
description: |
  WHEN: User asks to schedule a meeting with named attendees, find a common time
  for a group, set up a sync/standup/1:1, or book a slot for a topic. Phrases
  like "schedule a meeting with Alice and Bob", "find 30 min for the design
  review", "set up a kickoff with the platform team", "book a call next week".
  WHEN NOT: User wants to modify an event that already exists (use update-event
  directly), cancel an event (use delete-event), inspect their own day or week
  (use the agenda-brief skill), or import event details from text/image/PDF
  (use smart-import).
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags:
    - google-calendar
    - scheduling
    - productivity
  references: []
---

# Meeting Scheduler

Find a time that works for every attendee, then create one calendar event with
the right people, a Meet link, and an agenda. Never guess attendees and never
create the event without the user picking a slot.

## 1. Gather inputs

Collect these before touching the API. Ask one consolidated follow-up if any
are missing:

- Attendees: full names or handles. Resolve each to an email address. If you
  cannot resolve a name with high confidence, ask the user for the address.
- Duration: default 30 minutes when not stated.
- Preferred window: e.g. "tomorrow afternoon", "this week", "next Monday
  morning". Convert to an explicit ISO range in the user's timezone.
- Topic / title: a short summary line.
- Agenda: 2-5 bullet points if the user provides them; otherwise leave blank.
- Calendar to schedule on: default to the primary calendar.

If the user names a calendar other than primary, discover it:

```
list-calendars
```

Pick the matching `id`. Otherwise use `primary`.

## 2. Query availability

Call `get-freebusy` once with every attendee (include the user) over the
preferred window. Keep the window wide enough for options, not the whole month.

```
get-freebusy
  attendees: [user@example.com, alice@example.com, bob@example.com]
  time_min: 2026-06-17T09:00:00-07:00
  time_max: 2026-06-19T18:00:00-07:00
```

If any attendee returns an error or has no visible free/busy data, list the
failed addresses and ask whether to proceed without them.

## 3. Propose three slots

From the merged free/busy intervals, compute candidate start times for the
requested duration. Rank slots by:

1. All attendees inside 09:00-18:00 in their inferred timezones.
2. Avoid the first and last 30 minutes of the workday when possible.
3. Avoid back-to-back placement against existing busy blocks.
4. Earlier dates before later dates.

Present exactly three options to the user with localized times. Example:

```
1. Wed Jun 17, 14:00-14:30 PT
2. Thu Jun 18, 10:00-10:30 PT
3. Fri Jun 19, 15:30-16:00 PT
```

If fewer than three slots exist in the window, present what is available and
offer to widen the window. Do not pick a slot yourself.

## 4. Confirm and create

After the user picks a slot, echo the approval guard with the invite decision
folded in, and wait for an answer:

```
Creating "<title>" at <slot> with <attendees>.
Send invite emails to attendees? (yes / no — defaults to no)
Confirm? (yes / cancel)
```

On confirmation, call `create-event` on the chosen calendar with an
auto-created Meet link. Set `sendUpdates` according to the user's answer —
`all` if they said yes, `none` if no or no answer. The event row exists
either way; `sendUpdates` only controls whether attendees receive an email.

```
create-event
  calendar_id: primary
  summary: <title>
  attendees: [user@example.com, alice@example.com, bob@example.com]
  start: 2026-06-17T14:00:00-07:00
  end:   2026-06-17T14:30:00-07:00
  send_updates: none           # or "all" if user opted to notify
  description: |
    Agenda:
    - <bullet 1>
    - <bullet 2>
    Notes will be in: <link placeholder>
  conference_data:
    createRequest:
      requestId: <unique-id>
      conferenceSolutionKey:
        type: hangoutsMeet
```

Capture the returned event id and HTML link.

## 5. Echo result

After creation, surface the link and state explicitly whether invites went
out, so the user knows whether to follow up out-of-band:

```
Event created: <htmlLink>.
Invites: sent to all attendees   # or: not sent — share the link manually
```

Do not call `update-event` for any other field unless the user asks for a
change in the same turn. If the user later says "actually send the invites",
use `update-event event_id=<id> send_updates=all` (no other field changes).

## Inspection helpers

Use `get-event` only to confirm fields after creation when the user asks
"what did you book?". Use `search-events` only when the user asks whether a
similar meeting already exists before scheduling.

## Approval guard

Always echo the confirmation line before `create-event`. Never chain
create-event after a slot proposal without an explicit pick. Never include
attendees the user did not name, and never silently expand the window past
what the user requested.

## Out of scope

- Updating, rescheduling, or cancelling pre-existing events (route to
  update-event or delete-event directly).
- Daily or weekly agenda summaries (use the agenda-brief skill).
- Parsing event details from pasted text, screenshots, or PDFs (use
  smart-import).
- Responding to invitations on the user's behalf (use respond-to-event
  directly).
