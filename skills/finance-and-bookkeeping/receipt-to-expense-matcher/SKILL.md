---
name: receipt-to-expense-matcher
description: Match email receipts and local PDFs against a monthly company-card CSV statement, rename matched files, and list every missing receipt with owner and merchant.
category: Finance & Bookkeeping
apps: [Gmail, Outlook, Excel, Local Files]
approval_required: false
---

# Receipt to expense matcher

## When to use

Run this at month end (or before your card platform's accounting cutoff) to pair every company-card charge with its real tax receipt and pinpoint exactly which receipts are still missing.

Example prompt: "Match `Finance/2026-11/card-statement.csv` against receipts in Gmail and `Finance/2026-11/receipts/`, then save the reconciliation sheet to `Finance/2026-11/expense-match.xlsx`."

## Inputs & tools

- Monthly card statement CSV (`TransactionDate`, `PostingDate`, `Cardholder`, `Merchant`, `OriginalAmount`, `OriginalCurrency`, `BilledAmount`, `BilledCurrency`, `Status`).
- Email search access (Gmail or Outlook) for digital receipts, plus any local folder of uploaded receipts (`Finance/YYYY-MM/receipts/`).
- Output workbook `Finance/YYYY-MM/expense-match.xlsx` and matched receipts folder `Finance/YYYY-MM/matched-receipts/`.

## Workflow

1. Load the card statement CSV and drop `Pending` or reversed/voided authorizations (keep refunds as negative rows so they pair with refund receipts or credit memos).
2. Normalize merchant strings so statement abbreviations match real vendor names (for example, `AMZN MKTP` -> `Amazon`, `UBER *TRIP` -> `Uber`, `OPENAI *CHATGPT` -> `OpenAI`, `SQ *CAFE` -> Square merchant).
3. Search local `receipts/` first, then search Gmail/Outlook for receipts within a +/- 5 day window around `TransactionDate` (subscriptions and hotels often email the receipt 1 to 4 days before or after card posting).
4. Match each card line using these rules in order:
   - Exact match on `OriginalAmount` + `OriginalCurrency` + vendor within +/- 5 days.
   - Foreign-currency match where `OriginalCurrency != BilledCurrency`: compare against `OriginalAmount`, not `BilledAmount` (which includes card FX markup).
   - Tip/restaurant tolerance: if the merchant is dining or ride-share and the receipt is slightly lower than the card charge by 5% to 25%, flag as `Likely match (tip added - verify)` rather than marking unmatched.
   - Split shipments (e.g. Amazon charging one order in two card lines): check if two statement rows sum to one receipt total and note `Split charge of Receipt #...`.
5. Reject order confirmations and shipping notices when a real VAT/tax invoice is required (common with airlines, Apple, AWS, Google, and Meta). Flag those as `Order confirmation only - download VAT invoice from portal`.
6. Copy matched receipt files into `Finance/YYYY-MM/matched-receipts/` named `YYYY-MM-DD_Cardholder_Merchant_Amount.pdf` (never overwrite originals).
7. Write `expense-match.xlsx` with two tabs: `All Transactions` (every card line with match status, confidence, and filename) and `Missing Receipts` (grouped by cardholder so each person gets one clean checklist).

## Guardrails & approval gate

- Read-only on email and original card statements. Never email cardholders asking for receipts or upload files to Pleo/Expensify/Ramp without user approval.
- Never force a low-confidence match when two charges have the same amount (for example, two $20 SaaS seats on the same day): require invoice ID or last-4 card digits to distinguish them, or mark `Ambiguous - confirm`.

## Output format

```markdown
# Card receipt match: 2026-11

Checked 46 settled card charges (excluded 2 pending authorizations).
- Matched cleanly: 37 (80%)
- Needs VAT invoice instead of order confirmation: 3
- Likely match with tip difference: 2
- Missing receipt: 4

## Missing receipts by cardholder
### Alex (3)
- 2026-11-08 | SJ AB | SEK 645.00 | No email receipt found
- 2026-11-19 | Hotel Diplomat | SEK 2,890.00 | Booking confirmation found, final hotel folio missing
- 2026-11-24 | Figma | USD 45.00 (billed SEK 492.10) | Check billing portal

### Sara (1)
- 2026-11-14 | Uber *Trip | EUR 34.20 | No email receipt found
```
