---
name: legacy-portal-form-filler
description: Read rows from a local spreadsheet and populate web portals or legacy ERPs that have no API, pausing before final submission on every batch or record for human approval.
category: Operations & Back Office
apps: [Browser, Excel, Local Files]
approval_required: true
---

# Legacy portal form filler

## When to use

Use this when you must enter orders, customs declarations, supplier invoices, insurance claims, or compliance filings into an old web portal, government site, or ERP that has no API or CSV upload.

Example prompt: "Read pending rows from `Ops/customs/shipments-2026-12-14.xlsx`, fill each shipment form in the carrier web portal, and pause on the review screen before clicking Submit."

## Inputs & tools

- Source Excel or CSV sheet with a `PortalStatus` column (`Pending`, `Filled - Awaiting Approval`, `Submitted`, `Error`) and a `ConfirmationID` column so interrupted runs never submit the same row twice.
- Browser access to the target web portal (user already logged in, or ready to complete MFA/SSO login manually).
- Field mapping file `Space/ops/portals/<portal-slug>-map.md` (if available) documenting dropdown labels, date formats (`DD/MM/YYYY` vs `YYYY-MM-DD`), character limits, and required attachments.

## Workflow

1. Read the spreadsheet and filter to rows where `PortalStatus == Pending` (skipping any row already marked `Submitted` or with a non-empty `ConfirmationID`).
2. Validate every pending row locally before opening the browser:
   - Check required fields are non-empty, codes match expected formats (HS codes, VAT numbers, postal codes), numbers are positive where required, and referenced local attachment files actually exist on disk.
   - If a row fails pre-validation, mark it `Error: <exact missing field>` in a working copy and skip it rather than leaving half-filled portal forms.
3. Open the target portal in the browser. If the portal requires login, 2FA, BankID, or a CAPTCHA, stop immediately and ask the user to sign in first.
4. Before entering a new record, search the portal's existing drafts/submissions using the unique reference (such as PO number or shipment ID) to confirm the row was not already entered earlier.
5. Fill the form fields carefully one by one:
   - Handle portal quirks explicitly: wait for dependent dropdowns (Country -> Region, Client -> Site) to finish loading before selecting; verify currency/decimal formatting did not get silently mangled by browser locale (`1,250.50` vs `1250,50`).
   - Upload any required PDF attachments and confirm the portal shows the uploaded filename.
   - Read back the rendered values on the portal's review/summary screen and verify every key field (recipient, reference ID, amount, date) matches the spreadsheet exactly.
6. STOP before clicking the final `Submit`, `Confirm`, `Send`, or `Pay` button. Save the portal draft if supported, update `PortalStatus` to `Filled - Awaiting Approval`, and show the user a concise verification table comparing Spreadsheet vs Portal Screen.
7. Only after the user gives explicit approval (either per record or for a reviewed batch), click Submit, capture the portal's confirmation number and timestamp, and write `Submitted` + `ConfirmationID` back to the spreadsheet.

## Guardrails & approval gate

- Never click final `Submit`, `Approve`, `File`, `Order`, or `Pay` on any external portal without explicit human approval after verifying the filled screen.
- Never solve CAPTCHAs, bypass anti-bot checks, or store portal passwords in plain Markdown files.
- Never retry a submission blindly after a network timeout; refresh the portal's Sent/Submitted list first to verify whether the first click went through so you never create duplicate orders or double payments.

## Output format

```markdown
# Portal form fill ready for approval: Carrier Customs Portal

Batch source: `Ops/customs/shipments-2026-12-14.xlsx` (3 pending rows).
- Filled & verified on review screen: 2 rows
- Skipped (pre-validation failed): 1 row

## Ready to submit (paused on portal Review page)
| Row | Shipment Ref | Consignee | Declared Value | Attachment | Portal matches sheet? |
| --- | --- | --- | --- | --- | --- |
| 4 | SHP-2026-910 | Nordik AB (SE) | EUR 4,820.00 | `INV-910.pdf` uploaded | Exact match |
| 5 | SHP-2026-911 | Kestrel GmbH (DE) | EUR 1,950.00 | `INV-911.pdf` uploaded | Exact match |

## Skipped (needs fix in Excel)
- Row 6 (`SHP-2026-912`): Missing 8-digit HS tariff code; file `INV-912.pdf` not found in `Ops/customs/docs/`.

**Approval needed:** Check the two open portal tabs (or confirm the values above) and reply "submit 4,5" to complete submission and log confirmation IDs.
```
