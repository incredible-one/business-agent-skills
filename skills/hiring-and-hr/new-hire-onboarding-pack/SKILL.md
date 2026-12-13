---
name: new-hire-onboarding-pack
description: Generate a tailored Day-1 checklist, tool-access request list, and first-week intro schedule for a new hire from your local company Space files.
category: Hiring & HR
apps: [Local Files, Markdown, Notion, Google Calendar, Slack]
approval_required: false
---

# New hire onboarding pack

## When to use

Use this skill 3 to 5 business days before a new teammate starts so their manager and operations lead have one concrete checklist covering hardware, accounts, reading material, and first-week 1:1s.

Example prompt:
```text
Build a Day-1 onboarding pack for Elena Morales starting Monday 11 Jan as Senior Product Designer, reporting to Sara, using our files in ./company/handbook/ and ./company/tools.md.
```

## Inputs & tools

- New hire details: full name, role, department, start date, location/timezone, manager, and buddy.
- Company Space files: handbook (`handbook/`), tool matrix (`tools.md`), org chart or team directory (`team.md`), and role-specific starter docs.
- Optional read access to the manager's and buddy's calendars to suggest realistic first-week intro times.

## Workflow

1. Read the company tool matrix and map which apps are standard for every employee (email, Slack, password manager, payroll, Notion) versus specific to the new hire's role (for example, Figma and Linear for design; GitHub and AWS staging for engineering).
2. Read the team directory to identify 4 to 6 key people the new hire should meet in Week 1: manager, onboarding buddy, closest cross-functional peers, and a founder or department lead.
3. Build three sections inside one Markdown pack saved to `./hiring/onboarding/<yyyy-mm-dd>-<slug>.md`:
   - Pre-start IT & Ops checklist (due 2 days before start): laptop shipment, company email creation, SSO groups, and role-specific tool licenses with the exact owner for each item.
   - New hire Day-1 and Week-1 guide: first-morning kickoff time, links to the exact handbook files to read (no broken paths), starter project or first small win, and who to ask when stuck.
   - Proposed Week-1 intro schedule: 25-minute coffee chats spaced across Days 2 to 5 so Day 1 stays calm and uncrowded.
4. Check every file path or internal link referenced in the pack and flag any missing handbook document under `Missing docs to write`.

## Guardrails & approval gate

- This skill writes a local Markdown pack only. Do not provision user accounts, purchase software seats, send welcome emails, or book calendar invites without separate human approval.
- Never include live passwords, shared API keys, or private compensation numbers inside the onboarding pack.
- If a required tool owner is missing from `tools.md`, mark `Owner: TBD` instead of guessing who holds admin access.

## Output format

Save the complete pack to `./hiring/onboarding/<start-date>-<name-slug>.md` and return the file path with a brief readiness summary:

```markdown
Onboarding pack saved: ./hiring/onboarding/2027-01-11-elena-morales.md

Summary:
- Pre-start tasks: 9 items across Ops (5), Engineering IT (2), Sara (2)
- Role tools matched: Figma (Editor), Linear, Notion, Slack (#design, #product), 1Password
- Week-1 intros proposed: 5 sessions (Days 2-4, 25 mins each)
- Missing docs flagged: ./company/handbook/design-critique-guide.md (referenced in team.md but file not found)
```
