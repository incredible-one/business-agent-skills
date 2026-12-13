---
name: vip-thread-monitor
description: Scan inbox for unread emails from key clients, investors, and board members and write an urgent summary note so critical threads never sit unnoticed.
category: Inbox & Calendar
apps: [Gmail, Outlook, Slack, Local Files]
approval_required: false
---

# VIP thread monitor

## When to use

Run this every 2 to 4 hours during workdays (or before stepping into a long block of meetings) to make sure messages from board members, top accounts, legal counsel, or key partners are spotted immediately.

Example prompt: "Check Gmail and Outlook for unread emails from anyone in `Space/context/vip-senders.md` and write any open threads to `Space/inbox/vip-alerts.md`."

## Inputs & tools

- Local watchlist `Space/context/vip-senders.md` with columns or bullets for Name, Email/Domain, Role (`Board`, `Investor`, `Key Client`, `Legal`, `Bank`), and Escalation SLA (for example, `2h` or `same day`).
- Email read access (Gmail and/or Outlook).
- Optional local output file `Space/inbox/vip-alerts.md`.

## Workflow

1. Read `Space/context/vip-senders.md`. If the file does not exist, stop and ask the user to confirm their initial VIP list (or propose a starter list from recent recurring calendar attendees and sent mail).
2. Search Inbox (and Spam/Junk, in case an important thread was misfiled) for unread messages from any listed email address or domain, plus any thread where a VIP replied and the user has not answered yet.
3. Also catch indirect mentions: if a VIP is in CC on a thread with urgent keywords (`urgent`, `invoice`, `legal`, `outage`, `cancel`, `signature`, `board`), include it and label it `VIP in CC`.
4. For each matching thread, record:
   - Sender name, role, and wait time since receipt.
   - One-sentence summary of what they are asking or reporting.
   - Whether an attachment, deadline, or calendar conflict is mentioned.
   - Whether a draft reply already exists in Drafts.
5. Sort items by SLA breach risk first (oldest unreplied message relative to its SLA).
6. Write the current alert list to `Space/inbox/vip-alerts.md` (overwriting the snapshot with a timestamp, and appending newly seen alerts to a history section if requested). If zero VIP threads are waiting, report `All clear - 0 unread VIP threads` briefly without clutter.

## Guardrails & approval gate

- Strictly read-only on email. Never reply to a VIP, forward their email, or post confidential board/investor details into a public Slack channel without explicit approval.
- Never mark unread VIP emails as read when inspecting them.
- If a VIP email was found inside Spam/Junk, alert the user to inspect it manually rather than auto-moving it without checking for domain spoofing (verify SPF/DKIM/sender address matches the real domain, not a lookalike).

## Output format

```markdown
# VIP thread alert: 2026-12-14 11:30 CET

2 active VIP threads require attention (0 found in Spam).

## 1. [SLA at risk] Henrik Lindqvist (Board) - 3h 15m waiting
- **Subject:** Q4 board pack numbers + cash forecast
- **Summary:** Asking for the updated December cash runway slide before Wednesday's board call.
- **Deadline:** Tue Dec 15, 17:00 CET
- **Draft status:** No draft yet.

## 2. [VIP in CC] Clara Mendes (Enterprise Client - Atlas) - 45m waiting
- **Subject:** Re: SSO certificate expiry Friday
- **Summary:** Their IT engineer sent the new SAML metadata XML attachment and asked when we can swap it.
- **Deadline:** Before Fri Dec 18, 12:00 CET
- **Draft status:** No draft yet.
```
