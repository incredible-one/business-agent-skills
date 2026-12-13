---
name: interview-scheduler
description: Match candidate availability emails against interviewer calendars, handle timezone conversion, and draft calendar invites plus confirmation emails for approval.
category: Hiring & HR
apps: [Gmail, Outlook, Google Calendar, Microsoft 365 Calendar, Zoom, Google Meet]
approval_required: true
---

# Interview scheduler

## When to use

Use this skill when a candidate replies with open time windows and you need to coordinate one or more interviewers without back-and-forth email threads or double-bookings.

Example prompt:
```text
Check the latest email from Priya Nair for her interview availability, find a 45-minute slot with Alex and Sam next week on Google Calendar, and draft the invite and confirmation email.
```

## Inputs & tools

- Candidate email thread containing proposed days, times, and timezone (Gmail or Outlook).
- Read access to each interviewer's calendar (Google Calendar or Outlook Calendar) and working hours.
- Company Space interview guide (for example, `hiring/interview-stages.md`) for duration, video link rules, and interviewer prep notes.

## Workflow

1. Read the candidate's latest message and extract every offered window along with their stated timezone. Convert times using IANA timezone names (such as `America/New_York` and `Europe/Stockholm`) for the exact interview date, never fixed UTC offsets, because US and European Daylight Saving Time switches fall on different weeks in March and October. If the candidate gave times with no timezone, check their email signature or CV location; if still ambiguous, stop and draft a one-line clarifying question instead of guessing.
2. Check all required interviewers' calendars across the candidate's window. Respect working hours, focus blocks, and at least a 15-minute buffer before and after existing meetings.
3. Exclude lunch holds (12:00 to 13:00 in each interviewer's local time) unless no other slot exists.
4. Pick the earliest clean slot that works for everyone, plus one backup slot in case the human reviewer prefers another day.
5. Prepare two drafts for review:
   - A calendar invite draft with title (`Interview: <Candidate Name> - <Role>`), exact start/end times in UTC and both local timezones, attendee emails, video conferencing link placeholder, and a brief internal agenda (never paste private scorecards into the candidate-facing description).
   - A short confirmation email replying to the candidate thread, stating the exact date, time with timezone abbreviations (for example, `Tue 16 Dec, 14:00 CET / 08:00 EST`), duration, and who they will meet.
6. If zero slots overlap across all interviewers, do not force a conflict. Propose 3 fresh open windows from the team's calendars and draft a reply offering those times to the candidate.

## Guardrails & approval gate

- Pause for explicit human approval before creating or sending any calendar invite and before sending any email to the candidate.
- Double-check attendee email addresses character by character so internal hiring notes are never exposed to external recipients.
- Never reschedule or cancel an interviewer's existing meeting to make room without explicit permission.
- Show both the candidate's local time and the interviewer's local time in the approval preview so timezone math can be spotted in seconds.

## Output format

Present a compact approval card in chat before executing any send:

```markdown
Proposed slot: Tue 16 Dec 2026, 15:00-15:45 CET (09:00-09:45 EST)
Backup slot: Wed 17 Dec 2026, 16:00-16:45 CET (10:00-10:45 EST)
Interviewers free: Alex Chen, Sam Rivera (15m buffer verified)

Draft calendar invite:
- Title: Technical interview: Priya Nair (Backend Engineer)
- Attendees: priya.nair@example.com, alex@company.com, sam@company.com
- Video link: Auto-generate Google Meet on creation

Draft email reply to Priya Nair:
"Hi Priya, Tuesday 16 Dec at 9:00 AM EST (3:00 PM CET) works well for Alex and Sam. I have sent a calendar invite with the Google Meet link for a 45-minute technical chat. Let me know if anything comes up."

Approve to create the invite and send the reply?
```
