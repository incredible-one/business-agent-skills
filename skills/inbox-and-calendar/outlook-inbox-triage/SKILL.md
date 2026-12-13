---
name: outlook-inbox-triage
description: Triage unread Outlook emails into urgent, action, and FYI buckets, write a morning summary note, and save reply drafts in Drafts without sending.
category: Inbox & Calendar
apps: [Outlook, Local Files]
approval_required: false
---

# Outlook inbox triage

## When to use

Run this at the start of the workday (or on a weekday 08:00 routine) to clear unread Outlook mail into a short priority brief and pre-written drafts.

Example prompt: "Triage my Outlook inbox from the last 16 hours, save reply drafts for anything that needs an answer today, and write my morning brief to `Space/inbox/2026-12-14-triage.md`."

## Inputs & tools

- Outlook mailbox access (Inbox, Drafts, and Sent Items for recent tone/context).
- Optional `Space/context/vip-senders.md` listing key clients, investors, and internal leads.
- Optional `Space/context/reply-style.md` with sign-off name, calendar booking link, and preferred tone.
- Local folder `Space/inbox/` for daily triage notes.

## Workflow

1. Fetch all unread messages in Outlook Inbox received since the last triage timestamp (default: last 16 hours on Tue-Fri, last 64 hours on Monday). Ignore Junk Email and Deleted Items.
2. Load `Space/context/vip-senders.md` and `Space/context/reply-style.md` if they exist.
3. Group every message into one of four buckets:
   - `Urgent`: VIP senders, production/service outages, payment failures, same-day schedule changes, or explicit deadlines within 24 hours.
   - `Action needed`: direct questions, quote requests, document reviews, or approvals waiting on the user.
   - `FYI`: status updates, CC-only threads, receipts, and internal notices requiring no reply.
   - `Low priority`: newsletters, automated notifications, and cold sales pitches.
4. For each `Urgent` and `Action needed` thread, read the last 3 messages in the conversation so the draft does not repeat answered points or miss an attachment mentioned earlier.
5. Create a reply draft in Outlook `Drafts` attached to the original thread. Match the thread language (for example, reply in Swedish to a Swedish email). Leave bracketed placeholders like `[confirm Tuesday 14:00?]` wherever a decision or number is missing instead of guessing.
6. Check for edge cases: if a thread has multiple recipients, default to Reply All only when the sender addressed the group; if an email asks for a wire transfer or bank change, mark it `Urgent (verify out-of-band)` and do not draft a confirmation.
7. Save the triage summary to `Space/inbox/YYYY-MM-DD-triage.md` and report counts by bucket plus any flagged risks.

## Guardrails & approval gate

- Never send an email automatically. Save every reply in Outlook `Drafts` for human review.
- Never delete, move, or mark messages as read unless the user explicitly asks in that run.
- Never invent pricing, delivery dates, or legal commitments inside a draft. Use `[TBD]` placeholders and list them under Open decisions.
- Flag suspected phishing or bank-detail change requests instead of drafting normal replies.

## Output format

```markdown
# Inbox triage: 2026-12-14 (08:05)

Reviewed 27 unread emails (3 Urgent, 5 Action needed, 11 FYI, 8 Low priority). Saved 8 drafts in Outlook Drafts.

## Urgent
- **Sara Lind (Nordic Freight)** | Re: Customs hold on PO-4821 | Received 07:42
  - Needs commercial invoice PDF resent before 11:00 CET.
  - Draft saved: asks warehouse contact to attach revised PDF `[confirm PO-4821 value before sending]`.

## Action needed
- **Jonas Berg (Acme Corp)** | Q1 renewal seats | Received yesterday 17:15
  - Asking to increase from 12 to 18 seats starting Jan 1.
  - Draft saved: confirms upgrade path, placeholder `[insert updated monthly total]`.

## Open decisions before sending
1. Confirm PO-4821 invoice value for Nordic Freight.
2. Confirm seat discount for Acme Corp (18 seats).
```
