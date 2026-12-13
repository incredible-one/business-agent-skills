---
name: bank-statement-reconciler
description: Compare an exported bank CSV against an Excel ledger, reconcile opening and closing balances, and highlight unmatched items, fee deductions, and duplicate charges.
category: Finance & Bookkeeping
apps: [Excel, Local Files]
approval_required: false
---

# Bank statement reconciler

## When to use

Run this weekly or at month end to prove your cash ledger agrees with the real bank statement down to the cent, and catch duplicate debits, forgotten bank fees, or timing differences early.

Example prompt: "Reconcile `Finance/2026-11/seb-bank.csv` against `Finance/2026-11/cash-ledger.xlsx` and save the exception report to `Finance/2026-11/reconciliation-report.md`."

## Inputs & tools

- Bank export CSV (typically `BookingDate`, `ValueDate`, `Description`, `Reference`, `Amount`, `Balance`, or separate `Debit` and `Credit` columns).
- Local Excel ledger (`Date`, `Counterparty`, `Reference`, `AccountCode`, `Amount`, `Cleared`).
- Prior month's closing balance (from last month's reconciliation report or first row balance check).

## Workflow

1. Inspect the bank CSV formatting before parsing: detect delimiter (`,` vs `;`), decimal separator (`.` vs `,` in European exports), character encoding (UTF-8 vs ISO-8859-1), and sign convention (`Debit/Credit` columns vs signed `Amount`).
2. Verify statement integrity first: confirm `OpeningBalance + sum(AllBankRows) == ClosingBalance`. If the bank CSV itself does not tie out (missing rows, truncated export, or header subtotal included as a row), stop and report the exact gap before reconciling.
3. Run a duplicate-charge scan on the bank CSV alone: flag any two outflows with the exact same `Amount` and similar `Description` within 3 business days (excluding expected payroll or fixed per-seat items with distinct references).
4. Match bank rows against ledger rows in passes:
   - Pass 1 (Exact): same amount and matching reference/invoice ID within +/- 5 business days.
   - Pass 2 (Date + amount): same exact amount and counterparty name within +/- 5 business days.
   - Pass 3 (Many-to-one / batch payouts): check if a single bank payout (such as Stripe, Klarna, or a batch supplier payment file) equals the sum of multiple ledger rows on the same date window.
   - Pass 4 (FX and wire fee diffs): flag inflows or outflows where the reference matches a ledger entry but the amount differs by a typical bank fee ($5 to $45) or small FX spread.
5. Classify every remaining unmatched item into one of four clear buckets:
   - `In bank, missing from ledger` (common: bank account fees, interest, FX charges, direct debits).
   - `In ledger, not yet in bank` (timing items: transfers initiated on the last day of the month, uncleared checks).
   - `Amount mismatch` (wire fee deducted or typo in ledger entry).
   - `Possible duplicate` (flagged for dispute or vendor refund).
6. Write a new tab `Reconciliation_YYYY-MM` in the Excel workbook (leaving the original ledger tab untouched) plus a clean Markdown summary at `Finance/YYYY-MM/reconciliation-report.md`.

## Guardrails & approval gate

- Never modify, delete, or overwrite rows in the user's source ledger tab automatically; write reconciliation flags to a new tab or output copy.
- Never guess or auto-plug a rounding difference into a suspense account without showing the exact cents difference.
- If the CSV contains multiple bank accounts or currencies mixed in one file, split reconciliation per IBAN/currency rather than summing across currencies.

## Output format

```markdown
# Bank reconciliation: 2026-11 (Main SEK Account)

- **Bank opening balance:** SEK 1,240,500.00
- **Net movement (118 rows):** +SEK 184,210.50
- **Bank closing balance:** SEK 1,424,710.50 (CSV ties out: exact match)
- **Ledger closing balance:** SEK 1,428,960.50
- **Unexplained variance:** SEK -4,250.00 (fully explained by 3 items below)

## 1. In bank, missing from ledger (2 items, SEK -1,850.00)
- 2026-11-30 | Bank monthly fee + foreign wire fee | -SEK 350.00
- 2026-11-27 | Autogiro Fortnox AB | -SEK 1,500.00

## 2. In ledger, not yet in bank (1 item, SEK -2,400.00)
- 2026-11-30 | Outgoing transfer to Nordic Print | -SEK 2,400.00 (likely settles Dec 1)

## 3. Possible duplicate charges (1 flag)
- 2026-11-18 and 2026-11-19 | `CLOUDFLARE INC` | -SEK 2,140.00 twice within 24h (same amount, different auth codes - confirm with vendor).
```
