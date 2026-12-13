---
name: pdf-to-excel-extractor
description: Batch-extract structured fields and line-item tables from a folder of PDFs such as purchase orders, packing lists, or bills of lading into one verified Excel workbook.
category: Operations & Back Office
apps: [Excel, Local Files]
approval_required: false
---

# PDF to Excel extractor

## When to use

Use this when a supplier, warehouse, or freight forwarder dumps 10 to 200 PDFs (purchase orders, packing lists, bills of lading, inspection certificates) into a folder and you need one clean, verified Excel table instead of manual copy-pasting.

Example prompt: "Extract all purchase order header fields and line items from `Ops/incoming-pos/week-50/` into `Ops/incoming-pos/week-50-extracted.xlsx` and flag any PDF whose line totals do not match its document total."

## Inputs & tools

- Source folder of PDFs (native text PDFs and/or scanned image PDFs).
- Target schema: either specified in the prompt or in a template workbook `<folder>/schema.xlsx` defining exact column names for `Headers` and `LineItems` tabs.
- Output workbook `<folder>/<batch-name>-extracted.xlsx` plus an exceptions log `<folder>/<batch-name>-exceptions.md`.

## Workflow

1. Inventory every `.pdf` file in the input folder (including subfolders if asked) and check for unreadable, zero-byte, rotated, or password-locked files up front. Move nothing; log unreadable files in the exceptions tab.
2. Inspect 2 to 3 sample documents first to confirm layout variations across vendors (for example, Vendor A prints EU decimals `1.250,00` and dates `DD.MM.YYYY`, while Vendor B prints US decimals `1,250.00` and dates `MM/DD/YYYY`).
3. Extract into two normalized tabs in Excel so header values are never lost or duplicated ambiguously:
   - `Headers`: `SourceFile`, `DocType`, `DocNumber`, `DocDate` (ISO `YYYY-MM-DD`), `Counterparty`, `ShipTo`, `Currency`, `Subtotal`, `Tax`, `GrandTotal`, `LineCount`, `CheckStatus`.
   - `LineItems`: `SourceFile`, `DocNumber`, `LineNo`, `SKU`, `Description`, `Quantity`, `Unit`, `UnitPrice`, `LineTotal`, `PageNo`.
4. Normalize every extracted field consistently:
   - Convert all dates to `YYYY-MM-DD`.
   - Parse numbers as real Excel numeric values (not text strings) and normalize European comma-decimals cleanly.
   - Handle multi-page tables carefully: carry over table headers across page breaks and ignore repeated running subtotals ("Carried forward" / "Brought forward") so rows are never double-counted.
5. Run deterministic arithmetic checks on every PDF:
   - For every line item: verify `Quantity * UnitPrice == LineTotal` (within 0.02 rounding tolerance).
   - For every document: verify `sum(LineTotal) == Subtotal` and `Subtotal + Tax == GrandTotal`.
   - Mark `CheckStatus` as `PASS` only when all checks succeed; otherwise mark `MISMATCH` with the exact delta and page number.
6. Preserve `SourceFile` and `PageNo` on every single row so an operator can spot-check any anomaly in seconds.
7. Write `<batch-name>-extracted.xlsx` with real Excel `SUM` summary formulas on a `Summary` tab, and list every `MISMATCH`, `OCR low confidence`, or `Password-locked` PDF in `<batch-name>-exceptions.md`.

## Guardrails & approval gate

- Read-only on the source PDF folder; never delete, overwrite, or move source PDFs.
- Never silently "fix" a line price or quantity to force a document to balance. Keep the raw extracted values and mark `MISMATCH` so a human checks the original PDF.
- If a scanned PDF has blurry digits (common with `6`/`8` or `1`/`7`), flag `OCR low confidence - verify` instead of treating it as verified data.

## Output format

```markdown
# PDF batch extraction: week-50 purchase orders

Processed 34 PDFs from `Ops/incoming-pos/week-50/` -> `Ops/incoming-pos/week-50-extracted.xlsx`.
- Clean PASS: 31 PDFs (214 line items extracted)
- Arithmetic mismatch: 2 PDFs
- Password-locked / unreadable: 1 PDF

## Exceptions requiring manual check
1. `PO-88412_NordicSteel.pdf` (page 2): Line sum is EUR 14,820.00, printed GrandTotal is EUR 15,120.00 (delta EUR 300.00 - unitemized pallet fee printed in footer note).
2. `PO-88419_Kestrel.pdf` (page 1): Line 4 quantity looks like `18` or `10` on low-res scan; `18 * 42.00 = 756.00` matches LineTotal, flagged for quick visual check.
3. `PO-88425_Protected.pdf`: Password-locked PDF, skipped (0 rows added).
```
