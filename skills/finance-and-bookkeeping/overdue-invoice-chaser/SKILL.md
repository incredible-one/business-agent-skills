---
name: overdue-invoice-chaser
description: Identify overdue customer invoices across Xero, QuickBooks, Fortnox, or Excel, verify against recent bank receipts so paid customers are never chased, and draft polite reminders for approval.
category: Finance & Bookkeeping
apps: [Xero, QuickBooks, Fortnox, Excel, Gmail, Outlook]
approval_required: true
---

# Overdue invoice chaser

## When to use

Run this every Tuesday or Thursday morning to follow up on unpaid receivables without making the classic mistake of chasing a client who already wired the money yesterday.

Example prompt: "Check Fortnox for invoices more than 5 days overdue, cross-check against `Finance/bank-feeds/december-inflows.csv`, and draft reminder emails for my approval."

## Inputs & tools

- Receivables export or read access to Xero, QuickBooks, Fortnox, or a local `AR-aging.xlsx` sheet (`InvoiceNo`, `Customer`, `BillingEmail`, `IssueDate`, `DueDate`, `Currency`, `Total`, `AmountPaid`, `BalanceDue`).
- Latest bank statement CSV (past 14 days of incoming transfers) to catch unallocated payments.
- Email access (Gmail or Outlook) to check whether the customer already emailed a remittance advice or dispute, and to save drafts.
- Optional `Finance/ar-do-not-chase.md` listing accounts in active dispute, payment plans, or founder-handled exceptions.

## Workflow

1. Pull all open invoices where `DueDate` is at least 3 business days in the past (default grace period for bank clearing) and `BalanceDue > 0`.
2. Cross-check every overdue invoice against the bank inflows CSV using invoice number, OCR reference, customer name, and exact or near-exact amount (watch for international wire fees deducting $15 to $35 from the gross total).
3. Cross-check email for the customer domain over the last 14 days to catch:
   - Remittance advice saying payment was already sent.
   - An open dispute ("wrong PO number", "waiting on credit note").
   - A bounce on the original invoice email (wrong AP address).
4. Remove from the chase list any invoice that is matched to a bank receipt, on `ar-do-not-chase.md`, or currently disputed. Put those in a separate `Action needed (do not chase)` section instead.
5. Handle partial payments and credit notes cleanly: if a customer paid part of an invoice or has an unapplied credit note, state only the remaining `BalanceDue` and reference the partial payment date so you look sharp and accurate.
6. Choose the reminder tone by aging bucket:
   - 3 to 10 days overdue (1st nudge): warm check-in asking if the invoice reached AP, re-attaching invoice details (number, amount, due date, IBAN/payment link).
   - 11 to 25 days overdue (2nd nudge): direct and polite, asking for an expected payment date by end of week.
   - 26+ days overdue (escalation): firm, concise note flagging account hold or late-fee terms only if stated in the contract; CC the account owner.
7. Save each reminder as a draft in Gmail or Outlook `Drafts` (replied onto the original invoice thread if one exists), then show the full table and draft previews to the user for approval before sending.

## Guardrails & approval gate

- Never send a payment reminder without explicit user approval on the final list and email copy.
- Never chase an invoice if the bank inflows export is older than 48 hours without warning the user first.
- Never add late fees, interest charges, or collection threats unless the user confirms the contract terms allow it.

## Output format

```markdown
# Overdue receivables check: 2026-12-14

Found 6 overdue invoices totaling EUR 18,450.00. Drafted 4 reminders; held 2 back.

## Drafts ready for approval
| Customer | Invoice | Due | Days late | Balance due | Tier | Draft saved |
| --- | --- | --- | --- | --- | --- | --- |
| Northstar AB | INV-1042 | Dec 3 | 11 | EUR 4,200.00 | 2nd nudge | Drafts |
| Oakwood Ltd | INV-1048 | Dec 8 | 6 | EUR 2,850.00 | 1st nudge (after EUR 1,000 partial) | Drafts |

## Held back (do not chase)
- **Kestrel GmbH (INV-1039, EUR 6,400.00):** Bank CSV shows EUR 6,375.00 received Dec 11 (likely EUR 25 wire fee). Match in accounting instead of emailing.
- **Verve Studio (INV-1031, EUR 5,000.00):** Open email thread from Dec 10 requesting corrected PO number.

**Approval needed:** Review the 4 drafts in Drafts and reply with which invoice numbers to send.
```
