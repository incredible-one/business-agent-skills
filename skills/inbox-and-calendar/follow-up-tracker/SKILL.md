---
name: follow-up-tracker
description: Scan Sent mail from the last 7 to 14 days for unanswered threads, list what is waiting on a reply, and save short follow-up drafts in Drafts.
category: Inbox & Calendar
apps: [Gmail, Outlook, Local Files]
approval_required: false
---

# Follow-up tracker

## When to use

Run this twice a week (for example Tuesday and Friday mornings) to catch quotes, introductions, partner requests, and client questions that went quiet before they slip through the cracks.

Example prompt: "Check my Sent mail from 4 to 14 days ago for unanswered external emails, save brief follow-up drafts in Drafts, and write a tracker table to `Space/inbox/follow-ups.md`."

## Inputs & tools

- Email access (Gmail or Outlook) to read Sent Items, Inbox, and Drafts.
- Local tracker file `Space/inbox/follow-ups.md` (tracks threads already nudged or marked closed so you do not nag someone twice).

## Workflow

1. Read `Space/inbox/follow-ups.md` if present to see threads already marked `Closed`, `Won`, `Do not chase`, or `Followed up on <date>`.
2. Query Sent mail sent between 4 and 14 days ago (adjustable by prompt) to external recipients.
3. For each sent thread, inspect the full conversation to check whether:
   - Any external recipient replied after the user's last message (if yes, skip).
   - The user's last email was a closing pleasantry ("Thanks, sounds good!") that needed no response (if yes, skip).
   - A follow-up draft already exists or a nudge was sent within the last 5 days (if yes, skip).
   - An out-of-office auto-reply gave a return date that has not passed yet (if yes, list under `Waiting for return` and do not draft yet).
4. Rank remaining unanswered threads by business impact: active proposals/quotes, client deliverables awaiting sign-off, hiring/partnerships, then general outreach.
5. For each actionable thread, save a short (2 to 4 sentence) follow-up draft in `Drafts` on the original thread. Reference the specific item waiting (for example, "checking in on the Q1 quote I sent Dec 4") and give an easy way out ("if priorities shifted, just let me know"). Avoid passive-aggressive phrasing like "per my last email" or "just bumping this again".
6. Update `Space/inbox/follow-ups.md` with the open table, skipped OOO dates, and links/subjects of drafts created.

## Guardrails & approval gate

- Never auto-send follow-up emails. All nudges stay in `Drafts` until reviewed and sent by the user.
- Never draft a third consecutive unanswered follow-up without flagging it explicitly as `3rd touch - confirm whether to close out`.
- Check Sent mail and Inbox across aliases if the user sends from multiple addresses so you do not miss a reply sent to a secondary address.

## Output format

```markdown
# Unanswered follow-ups: 2026-12-14

Scanned 42 sent threads (Dec 1 to Dec 10). Saved 4 follow-up drafts in Drafts; 1 paused for OOO.

## Drafts ready to review
| Recipient | Subject | Sent | Days waiting | Draft angle |
| --- | --- | --- | --- | --- |
| Liam Shaw (Bramble) | Proposal: Q1 warehouse audit | Dec 4 | 10 | Ask if any scope questions came up |
| Nora Lind (Klara AB) | Signed MSA + onboarding date | Dec 6 | 8 | Confirm Jan 6 kickoff slot |
| Sam Patel (Vertex) | Intro to David | Dec 8 | 6 | Short check-in, offer two call slots |

## Paused (out of office)
- **Eva Novak (Helios):** Returns Dec 16. Re-check on Dec 17.
```
