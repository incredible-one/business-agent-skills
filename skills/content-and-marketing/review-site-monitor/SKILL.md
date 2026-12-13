---
name: review-site-monitor
description: Check public G2, Capterra, Trustpilot, and App Store review pages weekly, log new reviews into Markdown, and draft grounded replies for human approval.
category: Content & Marketing
apps: [Browser, Local Files, Markdown, G2, Capterra, Trustpilot]
approval_required: true
---

# Review site monitor

## When to use

Run this on a weekly routine so customer praise and product complaints on public review sites never sit unanswered for weeks, and recurring product friction gets handed straight to your roadmap notes.

Example prompt:
```text
Check our public review pages listed in ./marketing/review-urls.md, log any reviews posted after 2026-12-06 to ./marketing/reviews/log.md, and draft replies for any unanswered ones.
```

## Inputs & tools

- Config file (`./marketing/review-urls.md`) listing your exact public listing URLs on G2, Capterra, Trustpilot, Software Advice, or store pages.
- Existing append-only log (`./marketing/reviews/log.md`) so the agent knows which reviews were already captured.
- Browser access to read public review listings sorted by "Most Recent".

## Workflow

1. Read `./marketing/reviews/log.md` to get the last logged review date and review ID (or reviewer name + date) for each platform.
2. Visit each URL from `./marketing/review-urls.md`, sort reviews by newest first, and collect every review posted since the last check: platform, rating (stars/score), date, reviewer name/role, pros, cons, and whether a vendor reply already exists.
3. Append all new reviews to `./marketing/reviews/log.md` in reverse chronological order. Never edit or delete prior logged entries.
4. For every review without a vendor reply, draft a short, specific response (2 to 4 sentences):
   - Reference one concrete thing the reviewer actually mentioned (never paste a canned "Thanks for your valuable feedback!" template).
   - For a 1 to 3 star review: acknowledge the exact issue plainly, state what is fixed or how to reach a real person (`support@company.com`) to sort it out, and never get defensive or argue publicly.
   - For a bug or missing feature mentioned in cons: add a line to `./product/review-feedback-inbox.md` with the review link so the product team sees it.
5. If a platform gates review listings behind a CAPTCHA or login wall, record `NEEDS_MANUAL_CHECK` with the URL and move to the next site.

## Guardrails & approval gate

- Never post a public reply on G2, Capterra, Trustpilot, or any store without explicit human approval of the exact reply text.
- Never reveal private account details, billing history, or support ticket contents in a public reply (even if you recognize the customer).
- Never bypass CAPTCHAs or sign into vendor portals without human handoff if 2FA or a challenge appears.

## Output format

```markdown
Review check: 2026-12-13 (4 platforms checked, 2 new reviews logged)
Log updated: ./marketing/reviews/log.md

1. G2 | 5/5 | 2026-12-11 | Maya K. (Operations Lead)
   Cons noted: "Initial Outlook folder mapping took 10 minutes to figure out."
   Proposed reply:
   "Thanks for the honest breakdown, Maya. Glad the weekly invoice triage is saving your Mondays. Fair point on the Outlook folder setup; we are adding a one-click folder picker in the next release so it takes under a minute."

2. Trustpilot | 2/5 | 2026-12-09 | Thomas B.
   Cons noted: "Trial billed before I finished testing on Windows."
   Proposed reply:
   "Sorry about the surprise charge, Thomas. Email support@company.com with your account email and we will refund that right away and extend your trial if you still want to test on Windows."
   -> Also logged to ./product/review-feedback-inbox.md

Approve these replies to post (or edit wording)?
```
