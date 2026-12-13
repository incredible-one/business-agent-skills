---
name: contract-renewal-tracker
description: Scan a contracts folder for end dates, auto-renewal clauses, cancellation notice deadlines, and price-uplift terms, outputting a renewal calendar CSV and Markdown watchlist.
category: Operations & Back Office
apps: [Local Files, Excel, Google Calendar, Outlook Calendar]
approval_required: false
---

# Contract renewal tracker

## When to use

Run this monthly (or whenever you sign a new vendor agreement) so you never get trapped in an unwanted 12-month SaaS, lease, or agency auto-renewal because a 60-day cancellation window closed yesterday.

Example prompt: "Scan every signed agreement in `Space/legal/contracts/`, extract renewal dates and notice deadlines, save `Space/legal/renewals.csv`, and flag anything whose cancellation window falls within the next 90 days."

## Inputs & tools

- Local folder containing PDF/DOCX contracts, order forms, SOWs, and amendments (`Space/legal/contracts/`).
- Output files: `Space/legal/renewals.csv` and `Space/legal/renewal-watchlist.md`.

## Workflow

1. Recursively list all contract documents in `Space/legal/contracts/`. Group related files for the same vendor together so amendments, addendums, or newer Order Forms supersede older terms instead of producing contradictory rows.
2. Skip unsigned drafts, blank templates, and pure NDAs unless they include a commercial exclusivity or term obligation (list skipped files briefly at the bottom so coverage is transparent).
3. For every active commercial agreement, read the Term, Renewal, Termination, and Fees sections (not just the cover page) and extract:
   - `Vendor`, `ContractType` (SaaS, Office Lease, Agency, Insurance, Customer MSA), `SourceFile`.
   - `EffectiveDate` and `InitialEndDate` (ISO `YYYY-MM-DD`).
   - `AutoRenews` (`Yes`, `No`, or `Unclear`), plus `RenewalTerm` (e.g. `12 months`, `Month-to-month`).
   - `NoticePeriodDays` (for example, `30`, `60`, or `90` days prior to renewal).
   - `CancelByDate` (calculated strictly as `RenewalDate - NoticePeriodDays`, backed up to the preceding business day if it lands on a weekend).
   - `AnnualValue` and `Currency`, plus any `PriceUpliftClause` (such as `CPI + 3%` or `up to 7% annual increase`).
   - `Owner` (internal contact who signed or manages the vendor) and exact `ClauseReference` (section number and page number).
4. Check recurring edge cases explicitly:
   - Evergreen / month-to-month contracts: mark `RenewalDate = Rolling monthly` and record the notice window (e.g. 30 days from month end).
   - Multi-year contracts with an early break clause: record BOTH the break-clause notice deadline and the full end date.
   - Scanned contracts with faint signatures or missing effective dates: mark `EffectiveDate = Missing - check signature page` rather than guessing from the file's creation date.
5. Sort `renewals.csv` and `renewal-watchlist.md` by `CancelByDate` ascending (soonest deadline first), highlighting anything within 30 days as `URGENT` and 31 to 90 days as `UPCOMING`.

## Guardrails & approval gate

- Read-only on contract files. Never email vendors to cancel, renegotiate, or add live calendar reminders to shared calendars without user approval.
- Never give legal advice or interpret ambiguous termination language as certainty; quote the exact clause text and page number and flag `Confirm with counsel` where wording is unclear.

## Output format

```markdown
# Contract renewal watchlist: 2026-12-14

Scanned 24 files in `Space/legal/contracts/` (18 active commercial contracts, 4 NDAs skipped, 2 superseded order forms merged). Full table: `Space/legal/renewals.csv`.

## Action required within 90 days
| Status | Vendor | Annual value | Renewal date | Notice window | Cancel-by deadline | Auto-renew & uplift | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| URGENT (12d) | CloudCRM Inc | USD 18,600 | 2027-02-28 | 60 days | 2026-12-29 | Yes (12 mo), up to 7% uplift | `CloudCRM_OrderForm_2026.pdf` (p. 2, Sec 4.2) |
| UPCOMING (47d) | Fastighet AB (Office) | SEK 420,000 | 2027-10-31 | 9 months | 2027-01-29 | Yes (12 mo), CPI indexed | `Office_Lease_2024.pdf` (p. 5, Sec 9) |

## Needs verification (2)
- `PayrollCo_2025.pdf`: Effective date left blank on signature page; confirm start date before relying on renewal calculation.
- `InsureCorp_Policy.pdf`: Scanned annex page 4 unreadable; verify whether policy auto-renews.
```
