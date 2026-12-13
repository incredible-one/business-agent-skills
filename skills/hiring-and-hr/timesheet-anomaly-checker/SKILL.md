---
name: timesheet-anomaly-checker
description: Compare submitted weekly contractor or employee timesheets against project budgets and contracted rates, flagging overtime, missing days, or billing mismatches.
category: Hiring & HR
apps: [Local Files, Excel, CSV, Google Sheets, Harvest, Toggl, Clockify]
approval_required: false
---

# Timesheet anomaly checker

## When to use

Use this skill every Friday or Monday before approving contractor invoices or running payroll. It catches billing mistakes, forgotten entries, and creeping project overruns before money leaves the bank.

Example prompt:
```text
Check all weekly timesheets in ./finance/timesheets/2026-W50/ against ./finance/contractor-rates.csv and ./finance/project-budgets.xlsx, and write an exception report.
```

## Inputs & tools

- Weekly timesheet exports (`.csv`, `.xlsx`, or data pulled from Harvest, Toggl, or Clockify) containing person, date, project, hours, and optional billable rate.
- Master rate sheet (`contractor-rates.csv`) listing contracted hourly or daily rate, currency, and weekly hour cap per person.
- Project budget sheet (`project-budgets.xlsx`) with budgeted hours and hours already logged to date.

## Workflow

1. Load all timesheet files for the target week and standardize columns (`person`, `date`, `project`, `hours`, `rate`, `currency`, `notes`). Report any malformed rows or unknown date formats up front.
2. Check every person against `contractor-rates.csv`:
   - Flag any rate mismatch (even $1/hr difference) or unexpected currency.
   - Flag weekly total hours exceeding the contracted cap (or 40 hours by default if no cap is specified).
   - Flag single-day entries over 12 hours or weekend entries when the person has no weekend work clause.
   - Flag missing workdays (zero hours logged Monday through Friday) for full-time contractors or salaried staff, cross-checking any PTO list if provided.
3. Check every project against `project-budgets.xlsx`:
   - Add this week's hours to prior cumulative hours and flag projects crossing 80% or 100% of budgeted hours.
   - Flag hours logged to closed, archived, or unknown project codes.
4. Detect duplicate entries: identical person, date, project, and exact hour duration logged twice.
5. Write a clean Markdown exception report (and optional CSV summary) sorted by severity: `High` (rate error, duplicate, over 100% budget), `Medium` (overtime cap, unknown project), and `Low` (missing day, blank description).

## Guardrails & approval gate

- Read-only analysis plus local report generation. Never approve timesheets, reject contractor invoices, edit source files, or trigger payments.
- Never guess missing rates or round fractional hours; show exact raw numbers from both the timesheet and the contract sheet so finance can verify in seconds.
- Preserve currency symbols and never silently convert EUR, GBP, and USD into one total without showing the breakdown per currency.

## Output format

Write `./finance/timesheets/2026-W50/anomaly-report.md` and show the executive summary in chat:

```markdown
Timesheet audit: 2026-W50 (14 people, 492.5 total hours)
Report saved: ./finance/timesheets/2026-W50/anomaly-report.md

High severity (2):
- M. Kovacs | Rate mismatch: billed $115/hr on Project Orion, contract rate is $105/hr (+$380 delta).
- R. Silva | Possible duplicate: 4.0h logged twice on 2026-12-09 for "API refactor".

Medium severity (2):
- Project Atlas | Budget alert: 186 / 200 hrs used (93%, +24h this week).
- K. Lind | Weekly cap exceeded: 46.5h logged vs 40.0h cap.

Clean (10 people): No anomalies found.
```
