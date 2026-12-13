---
name: stale-deal-reviver
description: Find open CRM deals with no activity for 14 or more days, read the last email thread for each, and save specific non-pushy check-in drafts in Drafts.
category: Sales & CRM
apps: [HubSpot, Pipedrive, Attio, Gmail, Outlook, Local Files]
approval_required: false
---

# Stale deal reviver

## When to use

Run this every Monday morning before pipeline review to spot open deals silently drifting into "no decision" and prepare grounded, helpful check-in drafts instead of generic "just checking in" emails.

Example prompt: "Find all open deals in Pipedrive with no activity in the last 14 days, check my last email with each contact, save tailored check-in drafts in Gmail Drafts, and write a pipeline cleanup summary."

## Inputs & tools

- CRM read access (HubSpot, Pipedrive, or Attio) for open deals (`DealName`, `Stage`, `Value`, `Owner`, `LastActivityDate`, `ExpectedCloseDate`, `PrimaryContactEmail`).
- Email read and draft access (Gmail or Outlook) to read the last thread with each contact and save drafts.
- Local output note `Space/sales/stale-deals-YYYY-MM-DD.md`.

## Workflow

1. Pull all open pipeline deals (excluding `Closed Won`, `Closed Lost`, and `On Hold / Future Quarter`) where `LastActivityDate` is 14 or more calendar days ago.
2. For each stale deal, search Gmail/Outlook for recent messages involving the primary contact or their domain. Catch false positives first:
   - If the prospect actually replied or met with someone on the team and the CRM was not updated, move the deal to `CRM out of sync (active in email)` instead of drafting a cold revival note.
   - If the prospect explicitly said "circle back in March" or went on leave, note the exact date and do not draft an early nudge.
3. For truly quiet deals, read the last 2 messages in the thread and the last CRM call note to extract the exact open topic (for example, "waiting on IT security review", "comparing two pricing tiers", "budget freeze until Q1").
4. Classify each deal into one of three actions:
   - `Warm check-in` (14 to 30 days quiet): short 3-sentence draft referencing the exact previous topic and offering one small useful next step (e.g. sharing a 1-page security sheet or answering a technical question).
   - `Direct close-the-loop` (31 to 60 days quiet): polite 2-sentence note giving them an easy out ("Totally fine if priorities shifted for Q1 - should I close the file on our side or keep it open for February?").
   - `Recommend Close Lost` (60+ days quiet with 2+ unanswered follow-ups): do not draft another email; list for pipeline hygiene sign-off.
5. Save drafts inside the original email thread in `Drafts`. Keep every draft under 75 words, plain text, no exclamation-mark hype, and zero guilt-tripping.
6. Write the prioritized pipeline table (sorted by deal value descending) to `Space/sales/stale-deals-YYYY-MM-DD.md`.

## Guardrails & approval gate

- Never send emails or move deals to `Closed Lost` automatically. Drafts stay in `Drafts` and stage recommendations stay in the report for human sign-off.
- Never draft an email if the contact previously replied "not interested" or unsubscribed; flag the deal for `Closed Lost` instead.

## Output format

```markdown
# Stale deals review: 2026-12-14

Found 9 open deals with 14+ days of CRM inactivity (total EUR 112,000).
- Saved 5 tailored check-in drafts in Drafts
- Flagged 2 deals active in email (CRM needs sync)
- Recommended 2 deals for Closed Lost

## Drafts ready to review
| Deal | Value | Quiet | Action | Specific hook used in draft |
| --- | --- | --- | --- | --- |
| Atlas Freight | EUR 32,000 | 18d | Warm check-in | Referenced their IT security questionnaire from Nov 26 |
| Pine Health | EUR 18,000 | 38d | Close the loop | Asked whether Q1 rollout is still active or paused |

## CRM out of sync (no draft created)
- **Klara AB (EUR 24,000):** Client emailed Dec 11 asking for updated MSA; log activity in Pipedrive.

## Recommend moving to Closed Lost
- **Vex Media (EUR 12,000):** 68 days quiet, 3 unanswered touches since Oct 7.
```
