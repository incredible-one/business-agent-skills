---
name: weekly-time-audit
description: Analyze last week's calendar events by business category (customers, product, hiring, admin, internal) into a plain-English Markdown time breakdown.
category: Founder & Executive
apps: [Google Calendar, Microsoft 365 Calendar, Local Files, Markdown]
approval_required: false
---

# Weekly time audit

## When to use

Run this every Friday afternoon or Sunday evening when your week felt packed yet your top priorities barely moved. It shows where your hours actually went, how much unbroken focus time you had, and which recurring meetings ate half your week.

Example prompt:
```text
Audit my Google Calendar for 2026-12-07 to 2026-12-11 using category rules in ./company/time-categories.md, and append the summary to ./reviews/time-audit-2026.md.
```

## Inputs & tools

- Read access to the user's primary work calendar (Google Calendar or Outlook Calendar) for the target date range (default: previous Monday 00:00 through Sunday 23:59 in the user's local timezone).
- Optional categorization rules file (`./company/time-categories.md`) mapping domains, keywords, or recurring event names to buckets.
- Local Markdown file writer for saving or appending the weekly log.

## Workflow

1. Fetch all events in the target week and clean the dataset before counting a single minute:
   - Exclude all-day banners (`OOO`, `Public Holiday`, birthdays) and events you explicitly declined (`responseStatus == declined`).
   - Exclude personal blocks marked `Private` or on a personal calendar (log only total blocked personal hours if relevant, never private titles).
   - Resolve overlapping meetings so 1 hour is never double-counted: if two accepted events overlap, count the overlap once and list the clash under `Double-booked`.
2. Classify each attended event into one primary bucket:
   - `Customers & Sales`: external customer calls, demos, onboarding, renewals, support escalations.
   - `Product & Building`: design reviews, specs, engineering pairing, bug triage.
   - `Hiring & People`: candidate interviews, debriefs, 1:1s with direct reports.
   - `Company & Admin`: accounting, legal, investors, banking, vendor calls.
   - `Internal Syncs`: standups, all-hands, recurring team check-ins.
   - `Unclassified`: events with vague titles like "Quick sync" or "Catch up" where attendees do not clarify the bucket.
3. Calculate `Deep Work Windows`: count uninterrupted blocks of >= 90 minutes inside standard working hours (default 09:00 to 18:00 Mon-Fri) with zero meetings. Fragmented 30-minute gaps between calls do not count as focus time.
4. Compare this week's split against the prior week (if present in `./reviews/time-audit-2026.md`) and list the top 3 recurring meetings by total time spent.

## Guardrails & approval gate

- Strictly read-only on calendar; writes only to your local Markdown review file.
- Never decline, cancel, shorten, or reschedule any calendar event automatically. Suggest specific recurring meetings to audit or cut, and leave the decision to the human.
- Show exact hours and percentages that sum cleanly to 100% of scheduled meeting time (plus total unscheduled working hours separately).

## Output format

```markdown
# Time audit: 2026-12-07 to 2026-12-11
Total working hours (Mon-Fri 09:00-18:00): 45.0h
Scheduled meetings: 22.5h (50% of workweek) | Unscheduled: 22.5h
Deep work windows (>=90m unbroken): 5 blocks (11.5h total; 0 blocks on Tuesday)

| Category | Hours | % of meetings | vs last week |
|---|---:|---:|---:|
| Customers & Sales | 7.5h | 33% | +2.0h |
| Internal Syncs | 6.0h | 27% | +1.5h |
| Hiring & People | 4.5h | 20% | -1.0h |
| Product & Building | 3.0h | 13% | -2.5h |
| Company & Admin | 1.5h | 7% | 0.0h |

Top recurring time sinks:
1. Daily ops standup (5 x 30m = 2.5h)
2. Weekly GTM pipeline review (1.5h)
3. Product triage (1.5h)

Double-booked clashes: 1 (Wed 14:00, 30m overlap)
Unclassified events (1): "Sync w/ Mark" (Thu 11:00, 30m)
```
