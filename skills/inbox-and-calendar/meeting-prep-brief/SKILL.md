---
name: meeting-prep-brief
description: Build a 1-page Markdown brief 30 minutes before each external meeting by pulling recent email threads, calendar notes, and CRM context.
category: Inbox & Calendar
apps: [Google Calendar, Outlook Calendar, Gmail, Outlook, HubSpot, Pipedrive, Attio, Local Files]
approval_required: false
---

# Meeting prep brief

## When to use

Run this on a morning routine (or 30 minutes before an upcoming call) so you walk into every client, partner, or investor meeting knowing what was last promised and who is in the room.

Example prompt: "Prep 1-page briefs for all external meetings on my calendar today and save them in `Space/meetings/2026-12-14/`."

## Inputs & tools

- Calendar access (Google Calendar or Outlook Calendar) for today's events.
- Email search access (Gmail or Outlook) to read recent threads with each attendee.
- CRM read access (HubSpot, Pipedrive, or Attio) if connected, or local `Space/clients/` notes.
- Local folder `Space/meetings/YYYY-MM-DD/` for saving briefs.

## Workflow

1. List all calendar events for today (or the next 2 hours if run on a pre-meeting trigger). Filter out solo focus blocks, all-day holds, declined invites, and internal-only meetings unless the user asked for internal prep too.
2. For each meeting, extract the title, start/end time with timezone, video link, calendar description, and external attendee names and email domains.
3. Search email for the last 5 threads involving any external attendee email or their company domain. Pull:
   - The date and summary of the latest exchange.
   - Any open promises, attachments sent, or unanswered questions from either side.
4. Check the CRM (or `Space/clients/<company>.md`) for company stage, open deal value, owner, renewal date, and previous meeting notes. If no record exists, do a quick read of the company's homepage and note what they sell in 2 lines.
5. Check `Space/meetings/` for any prior brief or notes with the same company so recurring action items carry forward.
6. Write one concise Markdown file per meeting at `Space/meetings/YYYY-MM-DD/HHMM-<company-slug>.md`, capped at roughly 1 printed page so it can be scanned in 90 seconds.
7. If an attendee declined or proposed a new time in email without updating the invite, highlight that warning at the very top of the brief.

## Guardrails & approval gate

- Read-only across calendar, email, and CRM. Never email attendees, edit calendar descriptions, or modify CRM notes during prep.
- Distinguish verified facts from web lookups: label any external website summary as `(from public site)` and never guess revenue or headcount if not stated.
- If a contact email is a personal address (`@gmail.com`) with no prior history, note `No prior email or CRM history found` rather than attaching the wrong company.

## Output format

```markdown
# 14:00 CET - Acme Manufacturing (Q1 Pilot Review)

- **When:** 2026-12-14, 14:00-14:30 CET
- **Link:** https://meet.example.com/abc-defg
- **Attendees:** Karin Solberg (VP Ops, karin@acme-mfg.example), Tom Beck (IT Lead, tom@acme-mfg.example)
- **CRM:** Pilot stage | EUR 24,000/yr | Owner: Alex

## Context since last call (2026-11-28)
- Dec 4 email: Karin confirmed 6 team members completed onboarding; flagged slow CSV export on large PO batches.
- Dec 9 email: We promised an updated export benchmark before today's call (not sent yet).

## Open promises and risks
- **Ours:** Share updated CSV export timing before proposing full rollout.
- **Theirs:** Tom to confirm SSO requirement for 2027 Q1.

## Suggested agenda (30 min)
1. Review pilot usage from the 6 ops users (5 min).
2. Walk through CSV export fix and timing numbers (10 min).
3. Confirm Q1 contract scope, seat count, and IT sign-off date (15 min).
```
