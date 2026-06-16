---
name: agenda-brief
description: |
  Trigger when the user wants a read-only summary of upcoming calendar events: "what's on my calendar today", "what does tomorrow look like", "brief me on this week", "what's my next meeting", "morning briefing", "agenda for Friday", or "do I have any conflicts today".
  Do NOT trigger when the user wants to create, reschedule, cancel, or RSVP to events - route those to meeting-scheduler or the explicit create/update/delete tools. Do NOT trigger for free/busy lookups on other people or for finding meeting slots.
metadata:
  author:
    name: Memoh
    email: support@memoh.ai
  tags: [google-calendar, agenda, briefing, productivity]
  references: []
---

# Agenda Brief

Summarize the user's upcoming Google Calendar events in a single brief. Cover time, attendees, location, prep notes, and flag conflicts or back-to-back energy risks. This skill is strictly read-only.

## Step 1 - Resolve the window

Map the user's phrasing to a concrete `time_min` / `time_max` ISO 8601 pair in the user's local timezone:

- "today" / "morning briefing" -> now through end of today (23:59:59 local)
- "tomorrow" -> 00:00:00 to 23:59:59 of the next local day
- "this week" / "rest of the week" -> now through Sunday 23:59:59 local
- "next meeting" -> now through now + 12 hours, then keep only the first event
- explicit date ("Friday", "June 20") -> that full local day

If the user gave no window, default to today. If the timezone is unknown, ask once before proceeding; do not guess.

## Step 2 - Discover calendars

If the user has not specified a calendar, list available calendars so you can fan out to work + personal when both exist.

```
list-calendars
```

Pick `primary` plus any additional calendars the user has explicitly named or that are marked as primary work/personal. If only `primary` is returned, skip multi-calendar fan-out.

## Step 3 - Fetch the window

Call `list-events` once per calendar in scope. Use the resolved ISO window.

```
list-events
  calendar_id: primary
  time_min: 2026-06-16T00:00:00-07:00
  time_max: 2026-06-16T23:59:59-07:00
```

If the user has multiple calendars in scope, repeat with each `calendar_id`. Merge results, sort by start time, and de-duplicate events that appear on more than one calendar (same `id`).

## Step 4 - Drill into prep notes (selective)

For events that look high-stakes - external attendees, "review" / "interview" / "1:1" in the title, or descriptions truncated in `list-events` output - fetch the full record:

```
get-event
  calendar_id: primary
  event_id: <id>
```

Skip this for recurring stand-ups, focus blocks, and OOO holds. Budget at most three `get-event` calls per brief to keep latency reasonable.

## Step 5 - Render the brief

Produce a compact, scannable summary. For each event, include:

- Start - end time in local 24h or 12h matching the user's prior messages
- Title
- Attendee count, plus named attendees if four or fewer
- Location or video link (Meet / Zoom / Teams URL from `hangoutLink` or description)
- One-line prep note distilled from the description, agenda doc link, or attached files
- Calendar source label when multiple calendars were merged

After the list, surface two risk callouts:

- Conflicts - any pair of events whose intervals overlap. Show both titles and the overlap window.
- Back-to-back - any consecutive events with a gap of 5 minutes or less. Tag as an energy risk.

Close with: `Want me to draft pre-reads for any of these? (number to pick)`

If the window is empty, say so plainly and offer to widen the window (e.g. "Nothing on the calendar today. Want me to check tomorrow?"). Do not pad with filler.

## Output shape

```
Today, Tue Jun 16 (America/Los_Angeles)

1. 09:00-09:30  Eng standup
   5 attendees - Meet link
   Prep: review yesterday's blockers thread

2. 10:00-11:00  1:1 with Priya
   Just you two - room "Aspen"
   Prep: Q3 goal draft in linked doc

3. 13:00-14:00  Customer review - Acme
   8 attendees (external: 3) - Zoom
   Prep: pull MRR trend, last 4 tickets

Conflicts: none
Back-to-back: #2 -> #3 has 120 min gap (clear)

Want me to draft pre-reads for any of these? (number to pick)
```

## Out of scope

- Creating, updating, deleting, or RSVPing to events. Hand off to the scheduling skill or invoke `create-event` / `update-event` / `delete-event` / `respond-to-event` only on explicit user instruction outside this skill.
- Free/busy lookups for other people - use the freebusy skill.
- Importing events from text, images, or PDFs - that is the smart-import skill's job.
