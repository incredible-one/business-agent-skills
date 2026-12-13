---
name: changelog-to-release-notes
description: Turn raw git commit logs or merged PR lists into plain-English customer release notes and a short update email draft for approval.
category: Content & Marketing
apps: [Git, GitHub, Local Files, Markdown, Gmail, Outlook]
approval_required: true
---

# Changelog to release notes

## When to use

Use this skill right after tagging a release (or at the end of a two-week sprint) when engineering has 40 merged pull requests and customers need a 60-second summary of what got better without wading through refactor commits.

Example prompt:
```text
Generate customer release notes for v2.8.0 from commits between v2.7.0 and v2.8.0 in ./repos/app, write the Markdown entry to ./marketing/releases/v2.8.0.md, and draft our customer update email.
```

## Inputs & tools

- Local git repository or GitHub PR history between two tags, dates, or commit SHAs (`git log v2.7.0..v2.8.0 --merges --oneline` or PR list).
- Existing changelog (`CHANGELOG.md` or `./marketing/releases/`) to match your product's naming and formatting.
- Optional customer mailing list template and Gmail/Outlook draft tool.

## Workflow

1. Pull every merged PR or commit in the target range. Filter out noise immediately: dependency bumps (`chore(deps)`), CI tweaks, test-only commits, internal refactors, feature-flagged work that is still off for customers, and reverted commits (a PR merged then reverted in the same range should vanish completely).
2. Read the PR body or diff summary for each remaining item so you explain what changed for the user, not the internal code symbol. Example: `fix: debounce autosave hook (#412)` becomes "Fixed an issue where rapid edits in long notes could briefly revert the last typed sentence."
3. Group customer-visible changes into three plain buckets:
   - `New`: capabilities a user can try right now, with where to find them in the app.
   - `Improved`: speedups, clearer labels, or smoother existing flows.
   - `Fixed`: specific bugs users ran into, described plainly.
4. Check for breaking changes, required re-logins, or new permissions (such as an updated OAuth scope). Put those at the very top under `Action needed` so nobody misses them.
5. Check every product term against the actual UI text (never leak internal codenames, branch names, or database table names).
6. Draft two deliverables:
   - The Markdown release entry saved to `./marketing/releases/<version>.md`.
   - A short customer email draft (under 180 words) highlighting the top 2 or 3 changes and linking to the full changelog page.

## Guardrails & approval gate

- Never publish to your changelog site, post to social channels, or send the customer email without explicit human approval.
- Never claim a feature shipped if its PR is behind an unshipped feature flag or only merged to a staging/prerelease branch. When in doubt, list it under `Verify before publishing` and ask the engineer or founder.
- Strip internal issue IDs, customer names from bug reports, and security vulnerability details (if a security fix was merged, ask before mentioning it publicly).

## Output format

Save `./marketing/releases/<version>.md` and present both the release entry and email draft for sign-off:

```markdown
Release notes saved: ./marketing/releases/v2.8.0.md
Commits scanned: 47 | Customer-facing items kept: 9 | Filtered internal/reverted: 38

Verify before publishing (flag unclear):
- PR #429 "Multi-currency quote totals" (behind `ENABLE_FX_QUOTES` flag - confirm if on for all users)

Email draft (subject: What's new in v2.8.0: faster PDF imports and Xero line items):
Hi there,
We just shipped v2.8.0. Two highlights this week:
- Large PDF invoices (50+ pages) now import in under 3 seconds.
- Xero sync now carries individual line-item tax codes instead of one rolled-up total.
Full list of fixes: https://example.com/changelog/v2-8-0

Approve to publish release notes and queue the email draft?
```
