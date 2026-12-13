---
name: call-notes-to-crm
description: Convert raw call notes or meeting transcripts into structured CRM deal updates, owner-assigned next steps, and a client follow-up email draft, waiting for approval before updating the CRM.
category: Sales & CRM
apps: [HubSpot, Pipedrive, Attio, Gmail, Outlook, Local Files]
approval_required: true
---

# Call notes to CRM

## When to use

Run this right after a sales discovery call, demo, or renewal review so clean deal facts, risks, and next steps land in your CRM and your follow-up email draft is ready while the conversation is still fresh.

Example prompt: "Process my call notes in `Space/meetings/2026-12-14/acme-demo-notes.md`, draft the client recap email in Gmail Drafts, and show me the proposed HubSpot deal update."

## Inputs & tools

- Raw call notes or transcript file (Markdown, TXT, or meeting summary).
- CRM access (HubSpot, Pipedrive, or Attio) to inspect the current deal stage, fields, and contacts.
- Email draft access (Gmail or Outlook) to save the client follow-up recap.

## Workflow

1. Read the raw notes or transcript carefully and pull the existing CRM record for the company and deal (if one exists) so you see current stage, close date, deal value, and previously logged stakeholders.
2. Extract only verifiable facts stated on the call (never infer budget or timeline that nobody actually said):
   - Attendees and their roles (champion, decision-maker, technical blocker, procurement).
   - Pain points and concrete numbers mentioned (volume of invoices, team size, current tool cost).
   - Buying process, target go-live date, and explicit objections or risks.
   - Action items split strictly into `Our actions` and `Client actions`, each with a single owner and target date.
3. Recommend CRM field updates only where the call revealed new or changed facts (for example, moving stage from `Discovery` to `Proposal`, updating `ExpectedCloseDate`, or adding a newly met contact like their IT lead).
4. Draft a crisp client follow-up email saved in Gmail or Outlook `Drafts` (addressed to the external attendees who joined the call):
   - Thank them in one line without filler.
   - Recap the 3 to 4 key takeaways/requirements in plain bullets so they can correct any misunderstanding.
   - List agreed next steps with dates and attach or name any promised file (`[ATTACH: SOC 2 summary PDF]`).
5. Save a clean structured copy of the call summary to `Space/meetings/YYYY-MM-DD/<company>-crm-recap.md`.
6. Present the proposed CRM changes (field diffs, new contacts, tasks) and the follow-up email draft to the user and ask for explicit approval before updating the CRM or sending the email.

## Guardrails & approval gate

- Never modify live CRM fields, change deal stages, or create CRM contacts without explicit approval on the proposed diff.
- Never send the follow-up email automatically; keep it in `Drafts`.
- Strip internal-only candor from the client email draft (for example, keep "competitor pricing looked shaky" or "champion seemed unsure about CFO sign-off" strictly inside the private CRM note, never in the client recap).
- Verify speaker attribution on transcripts before assigning a quote or commitment to a specific person.

## Output format

```markdown
# Call recap & CRM update: Acme Manufacturing (2026-12-14)

- **Follow-up email:** Saved in Gmail Drafts (not sent). Reminder: attach `SOC2-Overview.pdf`.
- **Saved local recap:** `Space/meetings/2026-12-14/acme-crm-recap.md`

## Proposed HubSpot updates (pending approval)
- **Deal `Acme Q1 Rollout`:**
  - Stage: `Pilot` -> `Proposal Sent` (confirm if you want to wait until PDF goes out)
  - Amount: `EUR 24,000` -> `EUR 28,500` (expanded from 12 to 15 seats on call)
  - Close Date: `2026-12-31` -> `2027-01-20` (legal review needs 2 weeks)
- **New Contact to create:** `Tom Beck`, IT Lead (`tom@acme-mfg.example`), Role: Technical Evaluator.
- **Tasks to create:**
  - Send SOC 2 summary + revised 15-seat quote (Owner: Alex, Due: 2026-12-15)
  - Follow up with Tom Beck on SAML metadata test (Owner: Alex, Due: 2026-12-18)

**Approval needed:** Reply "update crm" to apply the HubSpot changes (edit stage/amount if needed).
```
