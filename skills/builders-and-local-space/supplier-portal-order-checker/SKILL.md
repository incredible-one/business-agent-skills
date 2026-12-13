---
name: supplier-portal-order-checker
description: Check open purchase order numbers against supplier web portals in the browser and update a local order-tracking sheet with current ETAs and delivery exceptions.
category: Builders & Local Space
apps: [Browser, Local Files, Excel, CSV, Google Sheets, Gmail, Outlook]
approval_required: true
---

# Supplier portal order checker

## When to use

Use this twice a week for hardware, ecommerce, manufacturing, or wholesale operations where suppliers do not offer an API and tracking status lives behind three different supplier web portals. Instead of clicking through 25 order pages every Tuesday, the agent gathers current statuses, flags delayed shipments, and drafts supplier follow-up emails for approval.

Example prompt:
```text
Check all open POs in ./ops/open-orders.xlsx against their supplier portals in the browser, write an updated sheet to ./ops/open-orders-2026-12-13.xlsx, and draft follow-up emails for any delayed shipments.
```

## Inputs & tools

- Open purchase order workbook (`./ops/open-orders.xlsx` or `.csv`) with columns: `po_number`, `supplier`, `portal_url`, `sku_summary`, `qty_ordered`, `promised_eta`, `last_status`, `supplier_contact_email`.
- Authenticated browser profile (Chrome/Edge companion or built-in browser) for supplier portals.
- Email draft access (Gmail or Outlook) for exception follow-ups.

## Workflow

1. Read `./ops/open-orders.xlsx` and filter to rows where `last_status` is not `Delivered` or `Cancelled`. Group open POs by `supplier` so each portal is visited once rather than logging in and out repeatedly.
2. For each supplier portal:
   - Navigate to the portal's order lookup or history page. If a login wall, MFA/2FA prompt, or CAPTCHA appears, stop immediately on that portal, mark its POs as `NEEDS_HUMAN_LOGIN` with the exact URL, and move on to the next supplier. Never bypass CAPTCHAs or anti-bot checks.
   - Look up each open `po_number` and capture: current portal status (`Processing`, `In Production`, `Shipped`, `Backordered`, `Partial Shipment`), updated ETA, carrier + tracking number (if shipped), and quantity shipped vs ordered.
3. Compare every portal result against `open-orders.xlsx` and flag exceptions:
   - `ETA_SLIPPED`: new portal ETA is later than `promised_eta` (show exact days slipped).
   - `PARTIAL_SHIP`: shipped quantity < `qty_ordered` with no backorder ETA listed.
   - `STUCK_STATUS`: order has sat in `Processing` past the promised ship date with no tracking number.
   - `PO_NOT_FOUND`: PO number missing in supplier portal (possible unacknowledged order).
4. Write the updated tracker to a dated copy (`./ops/open-orders-YYYY-MM-DD.xlsx`) preserving all prior columns and appending `checked_at`, `portal_status`, `updated_eta`, `tracking_number`, and `exception_flag`.
5. For any `ETA_SLIPPED`, `PARTIAL_SHIP`, `STUCK_STATUS`, or `PO_NOT_FOUND` order, draft one grouped follow-up email per supplier listing the exact PO numbers and specific questions.

## Guardrails & approval gate

- Read-only inside supplier portals: never click `Cancel Order`, `Modify Quantity`, `Approve Quote`, or `Confirm Receipt` on a supplier site.
- Never bypass CAPTCHAs, Cloudflare challenges, or MFA prompts; pause and hand that portal tab to the human.
- Never send supplier follow-up emails without explicit human approval of the exact draft text and PO numbers.
- Never overwrite the original `open-orders.xlsx` in place without backup; write a dated output workbook and summarize every changed row.

## Output format

```markdown
Supplier check complete: 18 open POs across 4 suppliers
Updated sheet: ./ops/open-orders-2026-12-13.xlsx

Summary:
- Shipped with tracking added: 6 POs
- On track (no change): 7 POs
- Exceptions flagged: 3 POs
- Blocked on login/2FA: 2 POs (Supplier: Apex Packaging - 2FA code required at https://portal.apexpack.com/orders)

Exceptions requiring follow-up:
1. PO-4412 (Nordic Metal) | ETA_SLIPPED: promised 2026-12-15 -> portal now shows 2026-12-23 (+8 days)
2. PO-4418 (Nordic Metal) | PARTIAL_SHIP: 300 of 500 units shipped, remaining 200 have no ETA
3. PO-4425 (Kova Parts) | PO_NOT_FOUND in portal (emailed Dec 8, no portal record yet)

Drafted 2 supplier emails (Nordic Metal covering PO-4412 & PO-4418; Kova Parts covering PO-4425).
Approve to send the 2 follow-up emails?
```
