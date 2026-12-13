---
name: monday-morning-briefing
description: Combine unread VIP emails, overdue invoices, this week's meetings, and open priorities into one scannable Monday 08:00 Markdown brief.
category: Founder & Executive
apps: [Gmail, Outlook, Google Calendar, Microsoft 365 Calendar, Xero, QuickBooks, Local Files, Markdown]
approval_required: false
---

# Monday morning briefing

## When to use

Schedule this as a weekly routine every Monday at 07:45 (or run it on demand before your first coffee). It replaces opening five tabs to figure out what is urgent, who is waiting on a reply, and which meetings need prep today.

Example prompt:
```text
Build my Monday briefing for the week of 2026-12-14 using Gmail, Google Calendar, Xero overdue invoices, and ./company/PRIORITIES.md, and save it to ./briefings/2026-12-14.md.
```

## Inputs & tools

- Email inbox (Gmail or Outlook) plus a VIP list file (`./company/vip-contacts.md`: key customers, investors, advisors, and leadership).
- Calendar (Google Calendar or Outlook Calendar) for Monday through Friday of the current week.
- Accounting app (Xero, QuickBooks, or Stripe) or local AR export for unpaid invoices past due date.
- Current priorities file (`./company/PRIORITIES.md` or `NOW.md`).

## Workflow

1. Scan unread or unanswered emails from the last 72 hours. Separate messages from addresses/domains in `vip-contacts.md` (plus any thread where the founder was directly asked a question) from newsletters, automated alerts, and CC-only threads.
2. Pull unpaid invoices where `due_date < today` and `amount_due > 0`. Cross-check recent bank feed deposits or payment confirmation emails from the last 48 hours so you flag `Likely paid, awaiting reconciliation` instead of falsely marking a paid client overdue.
3. Pull every accepted or tentative meeting for the next 5 business days:
   - List today's (Monday) schedule hour by hour with attendee company and 1 line of context from the last email or Space note.
   - For Tuesday through Friday, highlight only external meetings, board/investor calls, or sessions that require prep before they start.
   - Flag double-bookings, missing video links, or meetings with no agenda.
4. Read `./company/PRIORITIES.md` and pull any open item with a due date this week or marked overdue.
5. Keep the entire brief under one printed page (~400 to 600 words). Put decisions and blockers at the top so the founder can scan it in 90 seconds.

## Guardrails & approval gate

- Read-only across email, calendar, and accounting; writes only to `./briefings/<yyyy-mm-dd>.md`.
- Never send invoice chasers, accept/decline calendar invites, archive emails, or mark messages as read during the briefing run.
- If an integration (for example, Xero OAuth) fails or expires, print `Xero: token expired, skipped` in the Finance block instead of pretending there are zero overdue invoices.

## Output format

```markdown
# Monday brief: week of 2026-12-14

## Needs your decision today
- Reply to Astrid Holm (Nordic Ventures) about Q4 update timing (email received Sat 18:12).
- Calendar clash Tue 14:00: "Acme renewal" overlaps "Engineering sync".

## Overdue invoices (3 unpaid, EUR 14,200 total)
- INV-1042 | Kestrel AB | EUR 6,400 | 14 days overdue (no recent wire seen)
- INV-1048 | Harbor Co | EUR 4,800 | 4 days overdue (partial EUR 2,000 received Fri)
- INV-1051 | Mero Labs | EUR 3,000 | 2 days overdue (likely paid, wire notice in inbox)

## Today's meetings (Mon 14 Dec)
- 09:30-10:00 Weekly ops standup (internal)
- 11:00-11:45 Demo with Jonas Lind, FreightOps (asked about Outlook + Excel workflow)
- 15:00-15:30 1:1 with Sara (agenda missing)

## Key meetings later this week (prep needed)
- Wed 10:00 Q4 audit call with accountant (prep: reconcile Nov Stripe payouts)
- Thu 14:00 Final interview with Priya Nair (prep: review tech screen notes)

## Open priorities due this week
- Sign off v2.8 release notes (due Tue)
- Finalize Q1 hiring plan headcount (due Thu)
```
