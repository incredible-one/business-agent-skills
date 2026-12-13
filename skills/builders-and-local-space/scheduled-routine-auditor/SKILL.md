---
name: scheduled-routine-auditor
description: Inspect recurring agent routines, cron jobs, and recent run logs to catch silent failures, expired OAuth tokens, schedule drift, or noisy runs.
category: Builders & Local Space
apps: [Local Files, Markdown, Cron, Shell, Logs]
approval_required: true
---

# Scheduled routine auditor

## When to use

Run this weekly or monthly once you have more than 5 recurring agent routines, scheduled scripts, or cron/launchd jobs running across your business. Silent automation failures are the worst kind: nobody notices an overdue-invoice routine stopped running until three weeks later.

Example prompt:
```text
Audit all scheduled routines in ./routines/ and their logs from the last 14 days in ./logs/routines/, then write a health report to ./logs/routine-audit-2026-12-13.md.
```

## Inputs & tools

- Routine registry or schedule definitions (local routine Markdown/YAML configs, `crontab -l`, macOS `launchd` plists, or GitHub Actions schedules).
- Recent execution logs (last 14 to 30 days) containing timestamps, exit codes/status, duration, actions taken, and error output.
- Expected output folders (for example, `./briefings/`, `./marketing/intel/`) to verify that a "green" job actually produced fresh files.

## Workflow

1. Inventory every active routine into one master list: routine name, schedule (cron expression + timezone), last run timestamp, expected run count in the last 14 days, actual run count, and declared output target.
2. Check each routine against six concrete failure modes:
   - `SILENT_STOP`: expected to run at least once in the window, yet zero log entries exist (often caused by an expired cron entry, sleeping laptop, or disabled workflow).
   - `EMPTY_GREEN`: exited with status 0, yet the expected output file was not created or is byte-identical to last week when inputs changed.
   - `AUTH_ROT`: failing with `401`, `403`, `invalid_grant`, or OAuth refresh errors (list the exact app needing re-login).
   - `NOISY_ALERT`: ran 10+ times and generated low-value warnings or duplicate notifications every run.
   - `DURATION_SPIKE`: run duration jumped >2x compared to its 30-day median, or timed out before finishing.
   - `OVERLAP_CLASH`: two heavy routines scheduled at the exact same minute competing for the same file, browser session, or API rate limit.
3. For every failing or degraded routine, pull the exact last 10 lines of error output and propose one specific fix (re-auth token, stagger schedule by 15 minutes, add file-lock check, or retire unused job).
4. Write the audit report to `./logs/routine-audit-YYYY-MM-DD.md`.

## Guardrails & approval gate

- Audit is read-only across schedules and logs. Never edit crontabs, unload launchd agents, pause routines, delete log files, or trigger manual re-runs without explicit human approval.
- Never mask or truncate secrets if an error log accidentally printed an auth header; redact the token string (`[REDACTED]`) in the audit report and flag `SECRET_LEAK_IN_LOG` as Critical.

## Output format

```markdown
# Routine health audit: 2026-12-13 (14-day window)
Active routines: 11 | Healthy: 7 | Broken: 2 | Noisy/Degraded: 2
Report saved: ./logs/routine-audit-2026-12-13.md

Critical / Broken (2):
1. xero-overdue-check (daily 08:00 CET) -> AUTH_ROT: failed last 4 runs with `401 invalid_grant` (Xero refresh token expired Dec 9).
2. weekly-competitor-diff (Mon 07:00 CET) -> SILENT_STOP: 0 runs logged since Nov 30 (expected 2).

Degraded / Noisy (2):
3. monday-briefing & pr-triage -> OVERLAP_CLASH: both run Mon 07:45 CET and write to the same Git working tree. Suggest moving pr-triage to 08:05.
4. review-site-monitor -> DURATION_SPIKE: avg 42s -> 3m 18s after Trustpilot pagination change.

Proposed actions awaiting approval:
- Stagger pr-triage to Mon 08:05 CET.
- Re-enable weekly-competitor-diff and run one manual test.
- You will need to re-connect Xero OAuth in Settings -> Apps.

Approve the schedule edits?
```
