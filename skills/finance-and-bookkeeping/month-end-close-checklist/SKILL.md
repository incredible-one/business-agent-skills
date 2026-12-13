---
name: month-end-close-checklist
description: Assemble a clean month-end closing folder by checking for missing recurring bills, categorizing uncoded expenses, reconciling totals, and writing an accountant-ready summary.
category: Finance & Bookkeeping
apps: [Gmail, Outlook, Excel, Xero, QuickBooks, Fortnox, Local Files]
approval_required: false
---

# Month-end close checklist

## When to use

Run this on business day 1 to 3 of the new month so your accountant gets one tidy closing folder with zero missing recurring bills instead of chasing you with 15 follow-up emails.

Example prompt: "Run the month-end close checklist for November 2026 using `Finance/2026-11/` and compare recurring vendors against `Finance/2026-10/`, then build the closing folder and summary."

## Inputs & tools

- Current month folder `Finance/YYYY-MM/` (supplier invoices, sales invoices, bank CSV, company card CSV, payroll PDF).
- Previous month folder `Finance/<prev-YYYY-MM>/` to detect missing recurring monthly bills (rent, hosting, payroll, software subscriptions).
- Local `Finance/chart-of-accounts.md` (or prior month's coded sheet) mapping common vendors to account codes and VAT rules.

## Workflow

1. Create the structured closing package folder `Finance/YYYY-MM/closing-pack/` with subfolders:
   - `01-bank-statements/`
   - `02-sales-invoices/`
   - `03-supplier-invoices/`
   - `04-card-receipts/`
   - `05-payroll-and-taxes/`
2. Audit completeness against last month: list every vendor billed in `prev-YYYY-MM` that looks recurring (rent, internet, AWS, Google Workspace, Slack, payroll, accounting) and check whether a `YYYY-MM` invoice is present. Flag missing ones immediately.
3. Check sales invoice numbering continuity in `02-sales-invoices/`: verify there are no unexplained gaps in sequential invoice numbers (for example, `INV-1041` followed by `INV-1043` with `INV-1042` missing or voided without a note).
4. Categorize uncoded expenses in a staging workbook `Finance/YYYY-MM/closing-pack/expense-coding-draft.xlsx`:
   - Match known vendors to their historical account code and VAT treatment from `chart-of-accounts.md`.
   - Flag new vendors, capital purchases above the local asset threshold (e.g. laptops or monitors over EUR 500 / SEK 5,000), and prepaid annual contracts spanning more than one month so the accountant can accrue or depreciate them properly.
   - Leave uncertain items explicitly tagged `Needs accountant review` instead of guessing an account code.
5. Verify every bank account statement covers the full calendar month from day 1 through the last day of the month (no partial cutoffs) and confirm card receipt match percentage.
6. Write `Finance/YYYY-MM/closing-pack/SUMMARY-FOR-ACCOUNTANT.md` listing total inflows/outflows, missing items still awaited, one-off transactions needing context (such as founder loans, grants, or large equipment buys), and a checklist status.

## Guardrails & approval gate

- Never email the closing folder to the accountant, upload it to an accounting portal, or lock the accounting period automatically.
- Copy source files into `closing-pack/` rather than moving or deleting originals.
- Never fabricate missing receipts or estimate payroll/tax liabilities; list every missing document under `Open blockers` with the person responsible.

## Output format

```markdown
# Month-end close summary: 2026-11

Closing folder prepared at `Finance/2026-11/closing-pack/`.
Status: **2 open blockers before sending to accountant.**

## Checklist
- [x] Bank statements complete (Nov 1 to Nov 30, SEK + EUR accounts)
- [x] Sales invoices sequential (INV-1035 to INV-1052, 0 gaps; INV-1044 credited by CN-1044)
- [ ] Supplier invoices: 18 filed, **1 recurring bill missing** (Office rent - Fastighet AB)
- [ ] Card receipts: 43/46 matched (**3 missing**, listed in `expense-coding-draft.xlsx`)
- [x] Payroll summary and tax filing PDFs saved in `05-payroll-and-taxes/`

## Notes for accountant
- **Capitalized equipment candidate:** Apple Store invoice (2026-11-12, SEK 24,990.00, MacBook Pro for new hire).
- **Annual prepayment:** Linear annual plan (2026-11-05, USD 1,440.00 covering Nov 2026 to Oct 2027).
- **Foreign wire variance:** Customer INV-1039 arrived EUR 25.00 short due to intermediary bank fee.
```
