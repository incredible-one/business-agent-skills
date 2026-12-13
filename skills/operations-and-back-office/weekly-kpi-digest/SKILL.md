---
name: weekly-kpi-digest
description: Pull weekly revenue, cash, sales pipeline, support, and operations numbers from local CSVs or sheets into a crisp Friday executive Markdown report with week-over-week deltas.
category: Operations & Back Office
apps: [Excel, HubSpot, Pipedrive, Stripe, Local Files]
approval_required: false
---

# Weekly KPI digest

## When to use

Run this every Friday afternoon to compile one honest, comparable executive snapshot across revenue, pipeline, cash, support, and delivery without spending 90 minutes copying numbers out of five dashboards.

Example prompt: "Build the Week 50 KPI digest from `Space/data/week-50/` compared against `Space/reports/weekly/2026-W49.md` and save it to `Space/reports/weekly/2026-W50.md`."

## Inputs & tools

- Weekly data exports in `Space/data/week-NN/` (for example, `stripe-mrr.csv`, `bank-balances.csv`, `crm-pipeline.csv`, `support-tickets.csv`, `ops-fulfillment.csv`) or connected read-only app exports.
- Metric definitions file `Space/reports/kpi-definitions.md` (exact formulas for MRR, net new ARR, churn, weighted pipeline, SLA compliance) so definitions stay identical from week to week.
- Previous week's report `Space/reports/weekly/YYYY-W<prev>.md` for week-over-week (`WoW`) and 4-week trend comparisons.

## Workflow

1. Read `Space/reports/kpi-definitions.md` and last week's report first so every metric uses the exact same definition, currency, and reporting window (default: Monday 00:00 UTC to Sunday 23:59 UTC, or Monday-to-Friday noon if run Friday afternoon, stated explicitly at the top).
2. Verify data freshness and completeness before computing numbers:
   - Check the max timestamp inside every CSV. If a file is stale (older than 48 hours) or missing, mark that metric `Data missing / stale (last updated YYYY-MM-DD)` rather than silently repeating last week's number or printing zero.
   - Check currency consistency across Stripe, CRM, and bank balances; convert to reporting currency using one stated FX rate and date.
3. Compute core scorecard metrics programmatically (no mental math):
   - Revenue & Cash: MRR / weekly billed revenue, net new vs churned revenue, cash in bank, net cash burn/gain this week.
   - Sales & Pipeline: new qualified leads, meetings held, proposals sent, deals won/lost (count and value), total active pipeline closing this quarter.
   - Support & Delivery: tickets opened vs closed, median first-response time, open P1/SLA breaches, key ops throughput metric (orders shipped, onboarding completions, or uptime).
4. Calculate `WoW` delta (absolute and %) and flag any metric that moved more than +/- 15% or missed target, then inspect the underlying CSV rows to explain *why* in one concrete sentence (for example, "Revenue rose +EUR 3,200 due to 1 annual renewal from Oakwood, not recurring weekly run-rate").
5. Check for known data traps: exclude internal test accounts, refunded charges, and duplicate CRM deals when summing revenue or pipeline.
6. Write the finished digest to `Space/reports/weekly/YYYY-WNN.md` kept scannable (under 1.5 pages) with: Executive summary (3 bullets max), KPI Scorecard table, Top 3 wins/movements with root causes, and Top 3 risks or decisions for Monday.

## Guardrails & approval gate

- Never email the report to investors, the board, or company Slack channels automatically. Save the Markdown file locally and wait for founder review first.
- Never backfill or estimate missing metrics. Always report gaps plainly so leadership does not make decisions on invented numbers.
- If a metric definition changed since last week, show both old and new basis for one transition week so the delta is honest.

## Output format

```markdown
# Weekly KPI digest: 2026-W50 (Mon Dec 7 - Fri Dec 11, 14:00 CET)

Reporting currency: EUR (FX: 1 USD = 0.92 EUR, 1 SEK = 0.087 EUR).

## Scorecard
| Metric | W50 | W49 | WoW | Target | Status |
| --- | --- | --- | --- | --- | --- |
| Active MRR | EUR 48,200 | EUR 46,900 | +EUR 1,300 (+2.8%) | EUR 50,000 | On track |
| Cash in bank (all accounts) | EUR 412,500 | EUR 426,100 | -EUR 13,600 | > EUR 300k | Healthy |
| New qualified leads | 19 | 24 | -5 (-20.8%) | 20 | Watch |
| Closed-won value | EUR 14,400 (2 deals) | EUR 6,000 (1 deal) | +EUR 8,400 | EUR 10k/wk | Ahead |
| Support median first reply | 1h 40m | 1h 15m | +25m | < 2h | On track |
| Warehouse on-time ship rate | Data stale (Dec 4) | 97.4% | - | > 97% | Missing export |

## What drove the numbers
- **MRR +EUR 1,300:** Two new team accounts (+EUR 1,900) offset by 1 seat contraction at Pine Health (-EUR 600).
- **Cash -EUR 13,600:** Normal monthly payroll taxes paid Dec 10; EUR 18,450 in overdue receivables still pending.
- **Qualified leads -20.8%:** Paid search paused 2 days while landing page UTM tracking was fixed.

## Decisions for Monday
1. Pull updated week-50 fulfillment CSV from ops (`ops-fulfillment.csv` stopped updating Dec 4).
2. Review 4 overdue invoices > 5 days late before cash dips further ahead of Dec 25 payroll.
```
