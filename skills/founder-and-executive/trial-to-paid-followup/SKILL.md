---
name: trial-to-paid-followup
description: Review active trial accounts and onboarding notes to draft helpful, non-pushy check-in messages tailored to what each user is trying to automate.
category: Founder & Executive
apps: [Local Files, CSV, HubSpot, Stripe, Gmail, Outlook]
approval_required: true
---

# Trial to paid followup

## When to use

Use this skill twice a week (Tuesday and Thursday mornings) to check in on active trial users around Day 2 to Day 5 of their trial. Instead of generic drip blasts that everyone ignores, each draft references the actual workflow the user signed up to solve and offers one concrete next step.

Example prompt:
```text
Review active trials in ./gtm/active-trials.csv and onboarding notes in ./gtm/trial-notes/, then draft tailored check-in emails for accounts on Day 3 to Day 5 of their trial.
```

## Inputs & tools

- Trial roster export (`.csv` or CRM view from HubSpot/Stripe) with columns: `email`, `name`, `company`, `trial_start_date`, `trial_end_date`, `plan`, `apps_connected`, `last_active_date`, `unsubscribed`, `last_contacted_date`.
- Optional onboarding or demo notes (`./gtm/trial-notes/*.md`) stating what the user said they wanted to automate.
- Email inbox history (Gmail or Outlook) to check if the user already replied or has an open support ticket.

## Workflow

1. Filter the trial list before drafting anything:
   - Keep accounts currently in the Day 2 to Day 6 window with `trial_status == active`.
   - Skip anyone where `unsubscribed == true`, anyone already contacted in the last 72 hours, anyone who already converted to paid, or anyone with an unresolved urgent bug ticket (flag those under `Fix support ticket first` instead of sending a check-in).
2. Segment each eligible user by real behavior, not vanity guesswork:
   - `Connected & active` (connected >=1 app and ran tasks): ask how the first workflow held up and share one relevant Space skill or routine idea for their stack.
   - `Signed up, no app connected yet`: offer a 10-minute setup handoff or ask which single recurring chore they want to test first.
   - `Hit a friction point` (noted in onboarding or half-finished setup): address that exact blocker directly (for example, Outlook permissions or Excel path setup) with a 2-step tip.
3. Draft each email under 90 words, plain text, no marketing banners, no fake urgency ("Only 48 hours left!!"), and no calendar-link spam unless they already asked for a call.
4. Double-check every name, company name, and connected app spelling against the source CSV and email thread so there are zero merge-field errors (`Hi {{first_name}}`).

## Guardrails & approval gate

- Never send any email or DM without explicit human approval on the exact recipient list and draft text.
- Respect `unsubscribed` and prior "not interested" replies strictly; never re-contact opted-out leads.
- Never quote internal telemetry metrics in a creepy way ("I noticed you clicked button X at 2:14 PM"). Keep context natural ("Saw you were looking at connecting Xero and Outlook").

## Output format

Present every drafted message with the account context right above it so approval takes under two minutes:

```markdown
Eligible trials reviewed: 11 | Drafts prepared: 4 | Skipped: 7 (3 contacted <72h ago, 2 converted, 1 unsubscribed, 1 open bug ticket)

Hold - open support ticket first:
- lars@nordicops.se (Ticket #884: Windows Outlook OAuth error - resolve before emailing)

Draft 1 -> Hannah Park (hannah@brightstudio.co) | Day 4 | Connected: Gmail, Xero
Subject: Quick check on your Xero setup
"Hi Hannah, saw you got Gmail and Xero connected this week. How is the overdue invoice check running so far? If you want a ready-made Markdown rule for handling partial wire payments before reminders go out, happy to send over our template. - Philip"

Draft 2 -> Mateo Cruz (mateo@cruzfreight.com) | Day 3 | No apps connected yet
...

Approve sending these 4 drafts (or tell me which ones to edit/drop)?
```
