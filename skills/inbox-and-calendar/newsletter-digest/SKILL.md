---
name: newsletter-digest
description: Summarize subscribed industry newsletters from the past week into one Friday Markdown digest and archive the original emails once approved.
category: Inbox & Calendar
apps: [Gmail, Outlook, Local Files]
approval_required: true
---

# Newsletter digest

## When to use

Run this on a Friday afternoon routine to turn 15 to 40 unread newsletters into one 5-minute reading note without letting your inbox pile up.

Example prompt: "Summarize all newsletters received since last Friday into `Space/reading/2026-12-12-digest.md`, then show me the list of emails to archive before moving them."

## Inputs & tools

- Email access (Gmail or Outlook) with read and archive/label permissions.
- Optional `Space/reading/topics.md` listing priority topics (for example, EU privacy rules, logistics pricing, B2B SaaS sales) and senders to always keep in the inbox untouched.
- Local folder `Space/reading/` for weekly digests.

## Workflow

1. Load `Space/reading/topics.md` if available.
2. Search Inbox (or a dedicated `Newsletters` label/folder) for messages received in the last 7 days that match newsletter signals: `List-Unsubscribe` header, known newsletter domains (Substack, Beehiiv, ConvertKit, Ghost), or senders in the user's newsletter list.
3. Exclude transactional emails (invoices, security alerts, password resets, SaaS billing notices, shipping updates) even if they contain an unsubscribe link.
4. Read each newsletter and strip out ads, sponsor blocks, referral promos, and repeated boilerplate.
5. Cluster takeaways by topic instead of listing every newsletter one by one. For each takeaway, write 1 to 2 plain sentences stating the concrete fact, number, or change, followed by the source name and direct article URL.
6. Pull out at most 3 links worth reading in full under `Worth opening`, prioritizing items that match `Space/reading/topics.md`.
7. Save the finished digest to `Space/reading/YYYY-MM-DD-digest.md`.
8. Present the digest summary plus the exact list of newsletter message subjects and senders queued for archiving, and ask for approval before archiving them.

## Guardrails & approval gate

- Never delete newsletters permanently. Only archive (remove from Inbox, keep searchable in All Mail/Archive) after the user approves the archive list.
- Double-check every message before adding it to the archive queue so no invoice, customer reply, or contract renewal notice is misclassified as a newsletter.
- Never copy paywalled full text verbatim; summarize key facts in your own words with a link back to the original issue.

## Output format

```markdown
# Weekly newsletter digest: 2026-12-12

Processed 14 newsletters (Dec 5 to Dec 12). Excluded 3 transactional emails with unsubscribe links.

## Worth opening (3)
- **EU e-invoicing rollout dates updated** (Nordic FinOps Weekly): Belgium and Germany confirmed 2026-2027 B2B structured-invoice milestones. [Read](https://example.com/eu-einvoice)
- **Cold email deliverability changes in Outlook** (B2B Ops Dispatch): Microsoft tightened bulk DMARC enforcement for domains sending over 5,000 messages/day. [Read](https://example.com/dmarc)

## Quick notes by topic
### Pricing & finance
- Stripe published updated SEPA Direct Debit dispute timelines effective Feb 2027 (Payments Brief).

### Tools & ops
- Excel desktop added native regex functions to the general release channel (Spreadsheet Weekly).

## Ready to archive (14 emails)
- Nordic FinOps Weekly - Issue #118 (Dec 8)
- B2B Ops Dispatch - Dec 10 edition
- ... (12 more)

**Approval needed:** Reply "archive" to move these 14 emails out of your Inbox into Archive.
```
