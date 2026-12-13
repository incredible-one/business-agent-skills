---
name: gmail-enquiry-drafter
description: Draft accurate Gmail replies to inbound customer enquiries using a local pricing and FAQ Markdown file, saving every answer to Drafts for review.
category: Inbox & Calendar
apps: [Gmail, Local Files]
approval_required: false
---

# Gmail enquiry drafter

## When to use

Use this whenever customer or prospect questions arrive in Gmail (such as `hello@`, `sales@`, or a founder inbox) and you want grounded draft replies ready in Drafts without risking wrong quotes or unapproved sends.

Example prompt: "Check Gmail for unread customer enquiries labeled `Enquiries` from today, draft replies using `Space/docs/pricing-and-faq.md`, and list any questions our FAQ does not answer."

## Inputs & tools

- Gmail access (read inbox/labels, create thread drafts).
- Local source-of-truth file `Space/docs/pricing-and-faq.md` (plans, pricing, refund/SLA terms, common objections, booking link).
- Optional `Space/docs/tone-examples.md` with 2-3 real past replies written by the founder or support lead.

## Workflow

1. Read `Space/docs/pricing-and-faq.md` in full before reading the inbox so every fact, price, and limit is fresh.
2. Search Gmail for unread inbound threads matching the target query (default: `in:inbox is:unread -from:me -category:promotions -category:updates`). Skip threads that already have a draft saved.
3. Filter out non-enquiries (automated receipts, calendar notices, spam, newsletters).
4. For each real customer enquiry, extract:
   - Sender name, company (from signature or domain), and language.
   - Specific questions asked (list each one so none get skipped in multi-question emails).
   - Whether every question is covered by `Space/docs/pricing-and-faq.md`.
5. Draft a concise reply in Gmail `Drafts` inside the same thread:
   - Answer every question directly in the order asked, citing exact numbers and links from `Space/docs/pricing-and-faq.md`.
   - For any question not covered in the FAQ (custom SLA, enterprise security questionnaire, bulk discount), insert a clear bracketed note such as `[NEED INPUT: confirm whether annual invoice payment is available for 5 seats]`.
   - End with one concrete next step (a booking link or a simple yes/no question).
6. Append a summary log to `Space/inbox/YYYY-MM-DD-enquiries.md` listing drafts created, questions left unanswered by the FAQ, and suggested FAQ additions.

## Guardrails & approval gate

- Never send emails directly. Every reply stays in Gmail `Drafts` until a human reviews and clicks Send.
- Never quote prices, discounts, feature dates, or compliance claims that are not written in `Space/docs/pricing-and-faq.md`.
- If a customer is angry, threatens cancellation, or reports a billing error, still save a draft acknowledging the issue, mark it `High sensitivity` in the log, and do not promise a refund amount without approval.

## Output format

```markdown
# Gmail enquiry drafts: 2026-12-14

Drafted 3 replies in Gmail Drafts. Skipped 4 automated notifications.

| Sender | Subject | Status | Needs human input |
| --- | --- | --- | --- |
| Maya Chen (Kestrel) | Team plan + SSO | Draft saved | Confirm SAML timeline |
| Erik Holm (Vex) | Annual billing question | Draft saved | None (ready to send) |
| Priya Nair (Solo) | Refund on duplicate charge | Draft saved (High sensitivity) | Verify Stripe charge ID |

## Suggested FAQ updates
- Add a clear line on SAML SSO availability and minimum seat count.
```
