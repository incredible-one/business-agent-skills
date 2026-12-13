---
name: accounting-export-sync
description: Format monthly invoices, expenses, and bank entries into validated CSV or Excel import sheets tailored for Xero, QuickBooks, Fortnox, or Visma without touching live books until approved.
category: Finance & Bookkeeping
apps: [Excel, Xero, QuickBooks, Fortnox, Visma, Local Files]
approval_required: true
---

# Accounting export sync

## When to use

Use this to turn messy sales exports, Stripe/Shopify payouts, or categorized expense trackers into clean, schema-valid import files ready for Xero, QuickBooks Online, Fortnox, or Visma eEkonomi without corrupting live ledgers.

Example prompt: "Convert `Finance/2026-11/supplier-invoices.xlsx` and `Finance/2026-11/stripe-payouts.csv` into Xero import CSVs in `Finance/2026-11/xero-import/`, run all validation checks, and stop before uploading."

## Inputs & tools

- Source spreadsheets or exports (supplier bills, sales invoices, card expenses, or payout CSVs).
- Target accounting system (`Xero`, `QuickBooks`, `Fortnox`, or `Visma`) and local `Finance/chart-of-accounts.csv` (active account codes and tax rate names).
- Output directory `Finance/YYYY-MM/<system>-import/` for generated import files and a validation report.

## Workflow

1. Confirm the target accounting system and load `Finance/chart-of-accounts.csv` so every account code and tax code is verified against the real ledger (never invent tax labels).
2. Map source columns to the exact import template headers required by the chosen platform:
   - Xero Bills/Invoices CSV: `*ContactName`, `*InvoiceNumber`, `*InvoiceDate`, `*DueDate`, `*Description`, `*Quantity`, `*UnitAmount`, `*AccountCode`, `*TaxType`, `Currency`.
   - QuickBooks Online CSV: `Date`, `Description`, `Amount` (or split `Credit`/`Debit`), plus `Account` and `TaxCode` for journal imports.
   - Fortnox / Visma (Swedish BAS / SIE-ready CSV): verify 4-digit BAS account codes (for example, `4010`, `5410`, `6540`, `2641`), VAT code mapping, SEK rounding rules, and ISO dates `YYYY-MM-DD`.
3. Format dates, numbers, and encoding cleanly for the target platform:
   - Strip currency symbols (`$`, `EUR`, `kr`) and thousands separators from numeric fields.
   - Ensure UTF-8 encoding (with BOM only if required by Excel/Visma on Windows) and verify Nordic/accented vendor names survive cleanly.
   - Split multi-VAT invoices onto separate line rows sharing the same `InvoiceNumber` (for example, hotel room at 12% VAT and conference catering at 25% VAT).
4. Run automated pre-flight validation on the generated CSV before showing it to the user:
   - Zero blank required fields.
   - Every `AccountCode` and `TaxType` exists in `chart-of-accounts.csv`.
   - Every journal batch balances (`sum(Debits) == sum(Credits)` to 0.00).
   - No duplicate `InvoiceNumber` for the same contact inside the file or against last month's already-imported batch log.
   - Control totals match the source spreadsheet to the exact cent.
5. Save the validated CSVs and `validation-report.md` in `Finance/YYYY-MM/<system>-import/`.
6. Show the control totals, row count, and sample rows to the user and ask for explicit approval before uploading or calling any accounting API.

## Guardrails & approval gate

- Never push, import, or post entries into live Xero, QuickBooks, Fortnox, or Visma books without explicit user approval after reviewing the validation report.
- If importing via API after approval, always create bills/invoices in `DRAFT` status first unless the user explicitly asks for `AUTHORISED` / posted status.
- Reject the batch and stop if any account code is unmapped or if debits and credits fail to balance by even 0.01.

## Output format

```markdown
# Accounting import ready: Xero (2026-11)

Files written to `Finance/2026-11/xero-import/`:
- `xero-bills-2026-11.csv` (22 lines across 19 supplier bills)
- `xero-stripe-journal-2026-11.csv` (16 balanced journal lines)

## Pre-flight validation
- Required fields complete: PASS (38/38 rows)
- Account & tax codes verified against `chart-of-accounts.csv`: PASS
- Duplicate invoice numbers: PASS (0 duplicates)
- Journal balance check: PASS (Debits SEK 312,450.00 == Credits SEK 312,450.00)
- Control total vs source sheet: PASS (exact match)

**Approval needed:** Confirm whether you want to import these manually in Xero or have me push them as `DRAFT` entries via the Xero connection.
```
