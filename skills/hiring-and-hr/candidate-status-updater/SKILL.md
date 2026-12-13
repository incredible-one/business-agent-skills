---
name: candidate-status-updater
description: Update an applicant tracking sheet or ATS from interview notes and draft clear next-step or rejection emails for human approval.
category: Hiring & HR
apps: [Local Files, Excel, Google Sheets, Greenhouse, Ashby, Notion, Gmail, Outlook]
approval_required: true
---

# Candidate status updater

## When to use

Use this skill right after an interview debriefer drops raw notes into your Space folder or Notion, so your hiring pipeline stays accurate and candidates are not left waiting in silence.

Example prompt:
```text
Read today's interview notes in ./hiring/notes/2026-12-13/ and prepare stage updates for ./hiring/pipeline.xlsx plus draft emails for each candidate.
```

## Inputs & tools

- Interview notes in Markdown, Notion, or plain text, stating the interviewer's decision (`advance`, `hold`, or `reject`) and brief rationale.
- Applicant tracking spreadsheet (`.xlsx`, Google Sheets) or connected ATS (Greenhouse, Ashby, Lever).
- Company email templates in your Space (for example, `hiring/email-templates.md`) and Gmail or Outlook draft access.

## Workflow

1. Read each new interview note and match the candidate by full name and email address against the ATS or tracking sheet. If a name matches two candidates, stop and ask which record to update.
2. Verify that an explicit decision is recorded in the notes. If the note is mixed or missing a clear hire/no-hire call, mark the candidate as `Needs Debrief` instead of guessing a stage change.
3. Build a staged diff of ATS updates: candidate name, current stage, proposed new stage, decision date, interviewer summary (2 to 3 factual bullets), and next owner.
4. Draft the matching candidate email in Gmail or Outlook drafts:
   - For `advance`: state the next interview stage, expected length, who they will speak with, and ask for availability.
   - For `reject`: keep it warm, direct, and respectful. Thank them for their time, state clearly that you are not moving forward for this role, and avoid generic legal-risk critiques unless the hiring manager wrote approved, specific feedback.
   - For `hold`: draft no external email unless the candidate has waited more than 5 business days; if so, draft a short status check-in.
5. Present the full table of ATS updates and every drafted email in one review block.

## Guardrails & approval gate

- Never send candidate emails (especially rejections) without explicit human approval.
- Never mutate ATS stage fields or delete candidate rows until the human confirms the proposed diff.
- Do not invent personalized rejection feedback that the interviewer did not write down; unapproved reasons create legal and reputational risk.
- Check the candidate's previous email thread so you do not send a duplicate rejection or wrong role title.

## Output format

Show the staged ATS diff and email drafts together for one-pass review:

```markdown
Proposed ATS updates (./hiring/pipeline.xlsx):
| Candidate | Current stage | New stage | Owner | Action |
|---|---|---|---|---|
| Jonas Berg | Tech screen | Final loop | Nina | Draft next-step email |
| Clara Ortiz | Tech screen | Rejected | Hiring Mgr | Draft rejection email |
| Tom Weber | Hiring mgr | Needs Debrief | Philip | Hold (conflicting notes) |

Draft 1 - Jonas Berg (jonas@example.com)
Subject: Next step for Product Designer at Northwind
Body: ...

Draft 2 - Clara Ortiz (clara@example.com)
Subject: Update on your Product Designer application
Body: ...

Approve ATS updates and send the 2 emails? (Or reply with edits.)
```
