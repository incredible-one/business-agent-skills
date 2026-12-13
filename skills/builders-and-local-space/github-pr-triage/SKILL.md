---
name: github-pr-triage
description: Review open pull requests in a repository, classify risk, diff size, and CI check status, and group what needs human review first into a Markdown digest.
category: Builders & Local Space
apps: [GitHub, Git, Local Files, Markdown]
approval_required: false
---

# GitHub PR triage

## When to use

Run this each morning (or before a weekly release cut) when a repo has 8 to 40 open pull requests and reviewers waste time figuring out which PRs are ready to merge, which ones touch sensitive migrations or billing code, and which ones are stalled on broken CI.

Example prompt:
```text
Triage all open PRs in org/app-repo, flag any that touch database migrations, auth, or billing, and save the digest to ./engineering/pr-triage-2026-12-13.md.
```

## Inputs & tools

- GitHub CLI (`gh`) or connected GitHub integration with read access to the target repository's pull requests, check runs, and changed file lists.
- Optional high-risk path list (`./engineering/sensitive-paths.md`, such as `supabase/migrations/`, `billing/`, `auth/`, `.github/workflows/`).

## Workflow

1. List all open pull requests with metadata: PR number, title, author, draft status, base branch, created/updated dates, additions/deletions, changed file paths, review state (`APPROVED`, `CHANGES_REQUESTED`, `REVIEW_REQUIRED`), mergeable state, and CI check statuses.
2. Assign each PR a concrete size bucket (`XS` < 50 lines, `S` 50-200, `M` 200-600, `L` 600+, excluding lockfiles like `pnpm-lock.yaml` or generated snapshots so lockfile bumps do not distort PR size).
3. Tag concrete risk signals by inspecting actual changed file paths and diff headers:
   - `HIGH_RISK`: modifies DB migrations, auth/permissions, payment/billing logic, encryption, or CI/deployment workflows.
   - `CONFLICT`: merge conflicts against base branch.
   - `CI_FAIL`: required check failing (name the exact failing check, not just "CI red").
   - `STALE`: no commits or review activity in > 7 days.
4. Sort PRs into four actionable queues:
   - `1. Ready to merge or quick review`: non-draft, green CI, `XS`/`S` size, waiting only on human review or merge click.
   - `2. High-risk review needed`: non-draft, green CI, touches sensitive paths or `L` diff; needs senior reviewer.
   - `3. Blocked on author`: failing CI, merge conflicts, or `CHANGES_REQUESTED` older than 2 days.
   - `4. Drafts & stale`: draft PRs or inactive > 7 days (suggest ping or close).
5. Save the digest to `./engineering/pr-triage-YYYY-MM-DD.md` and show the prioritized summary in chat.

## Guardrails & approval gate

- Strictly read-only on GitHub. Never approve a PR, merge a branch, close a PR, dismiss a review, or post comments on GitHub during triage.
- Never trust a PR title alone; always inspect the changed file list (a PR titled "minor UI tweak" that also edits a SQL migration must be tagged `HIGH_RISK`).
- Report exact PR numbers and direct URLs so the reviewer can jump straight in.

## Output format

```markdown
# PR triage: org/app-repo (2026-12-13)
Open PRs: 14 (9 active, 3 drafts, 2 stale)

## 1. Quick review / ready (3)
- #618 Fix date timezone offset in CSV export (@sara) | XS (+18/-6) | CI green | Needs 1 review
- #621 Update Xero tax code mapping (@alex) | S (+84/-22) | CI green | Approved, ready to merge

## 2. High-risk review needed (2)
- #614 Add partial payment status column (@david) | M (+210/-40) | CI green | HIGH_RISK: touches `supabase/migrations/20261212_partial_pay.sql` and `billing/invoices.ts`

## 3. Blocked on author (4)
- #609 Retry webhook delivery (@linus) | M | CI_FAIL: `unit-tests (node-20)` | Updated 3d ago
- #602 Refactor Outlook folder picker (@sara) | L | CONFLICT with `main`

## 4. Drafts & stale (5)
- #581 Experimental PDF parser (@alex) | Draft | STALE (19 days idle)
```
