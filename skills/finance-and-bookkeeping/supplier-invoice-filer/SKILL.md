---
name: supplier-invoice-filer
description: Download PDF supplier invoices from Gmail or Outlook, rename them cleanly into a monthly folder, and log vendor, dates, currency, net, and VAT into an Excel tracker.
category: Finance & Bookkeeping
apps: [Gmail, Outlook, Excel, Local Files]
approval_required: false
---

# Supplier invoice filer

## When to use

Run this weekly (or before your bookkeeper's monthly deadline) to pull every PDF supplier bill out of your inbox or `invoices@` mailbox, save it with a predictable filename, and keep your monthly AP spreadsheet up to date.

Example prompt: "Pull all November 2026 PDF supplier invoices from Gmail `invoices@example.com`, file them in `Finance/2026-11/invoices/`, and update `Finance/2026-11/supplier-invoices.xlsx`."

## Inputs & tools

- Gmail or Outlook access to the mailbox where vendor bills arrive.
- Target monthly folder `Finance/YYYY-MM/invoices/` (created if missing).
- Monthly Excel workbook `Finance/YYYY-MM/supplier-invoices.xlsx` with a `Bills` tab and columns: `InvoiceDate`, `DueDate`, `Vendor`, `InvoiceNumber`, `Currency`, `NetAmount`, `VATAmount`, `VATRate`, `GrossAmount`, `PaymentRef`, `Category`, `Status`, `FileName`, `EmailSubject`.

## Workflow

1. Search the target mailbox for messages within the chosen date range that have PDF attachments or billing portal links (terms like `invoice`, `faktura`, `receipt`, `billing statement`, `credit note`, `kreditfaktura`).
2. Skip non-invoice PDFs such as marketing brochures, terms of service, signed contracts, or duplicate copies of an already-filed invoice. Deduplicate by `(Vendor, InvoiceNumber, GrossAmount)` against existing rows in `supplier-invoices.xlsx`.
3. Download each genuine invoice PDF into `Finance/YYYY-MM/invoices/` using the exact naming rule:
   `YYYY-MM-DD_VendorSlug_CurrencyAmount.pdf` (for example, `2026-11-14_AmazonWebServices_USD412.80.pdf`).
   Strip spaces and special characters from `VendorSlug`. If two bills share the same date, vendor, and amount, append `_<InvoiceNumber>`.
4. Parse every PDF and extract invoice date, due date, vendor legal name, invoice number, currency (ISO 3-letter code), net amount, VAT amount, VAT rate, gross total, and payment reference (IBAN, BG/PG, or OCR number).
5. Handle real-world invoice edge cases explicitly:
   - Credit notes: record `NetAmount`, `VATAmount`, and `GrossAmount` as negative numbers and prefix `FileName` with `CREDIT_` after the date (`2026-11-18_CREDIT_Figma_USD-45.00.pdf`).
   - Reverse-charge EU B2B invoices (0% VAT with reverse-charge text): set `VATRate` to `0% (Reverse Charge)` and `VATAmount` to `0.00`.
   - Password-protected or unreadable scanned PDFs: still save the file into `Finance/YYYY-MM/invoices/needs-review/`, add a row with `Status = Needs manual check`, and never fabricate numbers.
   - Multi-page statements that bundle several invoices: split or flag them clearly so totals are not double-counted.
6. Verify arithmetic on every parsed row (`NetAmount + VATAmount == GrossAmount` within 0.02 rounding tolerance). Flag any mismatch in `Status`.
7. Append only new rows to `supplier-invoices.xlsx`, preserving existing formulas and column widths, and print a summary grouped by currency.

## Guardrails & approval gate

- Never pay an invoice, schedule a bank transfer, or post bills into live accounting software in this skill.
- Never delete or permanently archive the original emails without asking first.
- If a vendor's IBAN or bank account number changed compared to previous months in `Finance/`, halt and flag `BANK DETAILS CHANGED - verify by phone` in bold at the top of the report.

## Output format

```markdown
# Supplier invoices filed: 2026-11

Filed 19 new PDFs (skipped 3 duplicates, flagged 2 for manual review).

## Totals by currency
- SEK: 84,320.00 gross (14,120.00 VAT) across 11 bills
- EUR: 2,480.00 gross (0.00 VAT, reverse charge) across 5 bills
- USD: 1,195.40 gross (0.00 VAT) across 3 bills

## Needs review
- `2026-11-19_NordicPrint_SEK4200.00.pdf` - scanned image blurry; net/VAT split could not be verified.
- `2026-11-22_HostCo_EUR890.00.pdf` - BANK DETAILS CHANGED vs October file (old IBAN ended in 4412, new ends in 9081). Verify before paying.
```
