---
name: calendar-rescheduler
description: Find conflict-free meeting slots across timezones and draft polite reschedule emails, waiting for approval before sending messages or moving calendar invites.
category: Inbox & Calendar
apps: [Google Calendar, Outlook Calendar, Gmail, Outlook]
approval_required: true
---

# Calendar rescheduler

## When to use

Use this when a conflict pops up, a flight changes, or a client asks to move a call and you need clean slot options converted across timezones without double-booking yourself.

Example prompt: "Move my Thursday 15:00 call with Dana (US Pacific time) to next Tuesday or Wednesday afternoon my time, and draft the reschedule email for my approval."

## Inputs & tools

- Calendar access (Google Calendar or Outlook Calendar) including any secondary/personal calendars checked for busy status.
- Email access (Gmail or Outlook) to read the existing thread and draft the reschedule note.
- User working-hours preference (default: 08:30-17:30 local time, 15-minute buffer before/after calls, no lunch-hour bookings 12:00-13:00 unless requested).

## Workflow

1. Locate the exact event to move and verify its duration, attendees, organizer status (whether the user owns the invite), and the other party's timezone (from the original email, calendar metadata, or office location).
2. Scan all connected calendars across the requested window for free slots that match the event duration plus a 15-minute buffer on both sides.
3. Convert candidate slots into the other party's timezone and filter out unreasonable hours for them (before 08:00 or after 18:00 their local time, unless the user explicitly allowed it).
4. Pick 3 clear options spread across different times or days so the recipient is likely to have at least one open.
5. Do not cancel or move the live calendar invite yet. Keep the existing invite intact until the recipient confirms (or until the user approves moving it immediately).
6. Draft a short, polite reschedule email in Gmail or Outlook `Drafts` inside the existing thread. State the reason briefly (one clause, no over-explaining), list all 3 options with day of week, date, and both timezones (for example, `Tue Dec 16, 16:00 CET / 07:00 PT` -> skip if before 08:00 PT, pick `17:00 CET / 08:00 PT`), and offer to update the invite once they pick one.
7. Present the proposed slots and exact email text to the user and ask for confirmation before sending or touching the calendar invite.

## Guardrails & approval gate

- Always pause for explicit approval before sending the reschedule email or modifying/canceling any calendar event.
- Double-check daylight saving time offsets on the exact target date rather than assuming a fixed hour difference.
- If the user is not the calendar organizer, warn them that updating the invite locally will not move it for other attendees; ask the organizer in the email draft to move the invite.
- Never disclose private details of the conflicting meeting (such as medical visits or another client's name) in the reschedule note.

## Output format

```markdown
# Reschedule plan: Product sync with Dana Park

- **Current slot:** Thu Dec 18, 15:00-15:30 CET (06:00 PT) - unchanged until approved
- **Other party timezone:** America/Los_Angeles (PT, CET - 9h on Dec 22-23)

## Proposed conflict-free slots
1. Mon Dec 22, 17:00-17:30 CET (08:00-08:30 PT)
2. Tue Dec 23, 17:30-18:00 CET (08:30-09:00 PT)
3. Tue Dec 23, 18:30-19:00 CET (09:30-10:00 PT) [outside default 17:30 CET - include?]

## Draft email (saved in Drafts, not sent)
Subject: Re: Product sync

Hi Dana,

Something came up on Thursday at 15:00 CET. Could we move our 30-minute sync to one of these times instead?

- Mon Dec 22, 08:00 PT (17:00 CET)
- Tue Dec 23, 08:30 PT (17:30 CET)

Let me know what fits best and I will update the calendar invite.

Best,
Alex

**Approval needed:** Confirm which slots to offer and whether I should send this draft now.
```
