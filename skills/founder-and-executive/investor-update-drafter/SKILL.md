---
name: investor-update-drafter
description: Assemble monthly or quarterly KPIs, product wins, honest misses, cash runway, and concrete intro asks from local finance sheets and notes into a crisp investor update draft.
category: Founder & Executive
apps: [Local Files, Excel, Google Sheets, Markdown, Gmail, Outlook]
approval_required: true
---

# Investor update drafter

## When to use

Use this at the start of each month or quarter once bookkeeping closes. Investors read 20 updates a week; this skill turns raw spreadsheets and weekly Space notes into a tight, honest 3-minute email with verified numbers and clear asks.

Example prompt:
```text
Draft our November 2026 investor update using ./finance/2026-11-pl.xlsx, ./finance/kpi-tracker.xlsx, and ./company/weekly-notes/2026-11*.md. Save to ./investors/updates/2026-11-draft.md and prepare an email draft.
```

## Inputs & tools

- Closed monthly/quarterly finance workbook (`pl.xlsx` or `kpi-tracker.xlsx`) with MRR/ARR, cash balance, net burn, headcount, and prior-period comparison rows.
- Weekly founder notes or changelog files from the period covered.
- Prior investor update (`./investors/updates/<prev-period>.md`) to keep metric definitions identical month over month.
- Investor distribution list (`./investors/recipients.csv`) with email, fund name, and BCC rules.

## Workflow

1. Read the prior investor update first so every KPI matches the exact same definition (for example, net new MRR vs gross MRR, ending cash vs average cash). If a metric formula changed in the spreadsheet, flag the change explicitly instead of silently swapping definitions.
2. Pull the headline KPI table directly from the workbook cells and verify every calculation:
   - Month-over-month % change: `(current - prior) / prior`.
   - Runway in months: `ending_cash / trailing_3_month_avg_net_burn` (state the formula used; if net burn was positive cashflow, write `Cashflow positive`).
   - If any figure in the sheet is marked draft, unclosed, or `#REF!`, insert `[CONFIRM: <metric>]` instead of inventing a number.
3. Distill the period's Space notes into three short, factual blocks:
   - `Highlights` (2 to 4 concrete wins with dates or customer counts, no spin).
   - `Lowlights & misses` (1 to 3 honest things that slipped, churned, or broke, plus what changed because of it).
   - `Next 30 days` (top 3 measurable targets for the coming period).
4. Draft `How you can help` with 1 or 2 ultra-specific asks (for example, "Intro to a head of finance at a 50-person EU SaaS company" rather than "Any customer intros").
5. Save the full update to `./investors/updates/<yyyy-mm>-draft.md` and create a single email draft using BCC for the investor list (never put all investors in `To:` or `CC:` unless the file explicitly specifies a shared thread).

## Guardrails & approval gate

- Never send an investor update automatically. Always pause for explicit founder sign-off on every number, claim, and recipient address.
- Never publish or extrapolate unclosed revenue, signed-but-unpaid verbal deals, or projected bookings as realized revenue.
- Check recipient list hygiene: verify all external recipients are in `BCC:` and remove anyone marked `inactive` or `prospective` in `recipients.csv`.

## Output format

```markdown
Draft saved: ./investors/updates/2026-11-draft.md
Email draft queued in Gmail (To: founder@company.com, BCC: 14 active investors)

Metric check against ./finance/2026-11-pl.xlsx:
| Metric | Oct 2026 | Nov 2026 | Change |
|---|---:|---:|---:|
| Cash balance | $1,480,000 | $1,412,000 | -$68,000 |
| Net burn | $74,000 | $68,000 | -8.1% |
| Runway (3m avg burn) | 20.0 mo | 19.9 mo | -0.1 mo |
| Paying customers | 62 | 71 | +14.5% |

Items needing founder check before sending:
- Confirm whether the $12k annual prepay from Acme (invoiced Nov 29, paid Dec 2) stays in Dec cash.
- Review Ask #2 (candidate referral for Senior Frontend role).

Approve to send to the 14 BCC recipients?
```
