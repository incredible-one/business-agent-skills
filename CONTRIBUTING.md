# Contributing to business-agent-skills

This repository holds plain Markdown skills for AI agents that handle real business work across email, calendars, spreadsheets, accounting tools, CRMs, web portals, and local files. Every skill works in Incredible Space as well as Claude Code, Codex, OpenCode, and Cursor.

## What makes a good skill

A skill belongs here if a founder, operator, finance lead, or salesperson can drop it into their workspace and run it on Monday morning without rewriting it.

Keep these standards in mind before opening a pull request:

- Solve one concrete recurring job (for example, chasing overdue invoices or prepping a 1-page brief before a call), not a vague category.
- Write steps an agent can actually execute. Name exact file paths, folder layouts, spreadsheet columns, and edge cases to check.
- Use plain, direct language. Cut filler, buzzwords, and vague advice.
- Never include real customer data, personal emails, phone numbers, API keys, or private company figures in examples. Use clearly fictional placeholders like `Acme Supply` or `billing@example.com`.

## Approval-gate standard

Any skill that touches external systems or money must follow human-in-the-loop defaults:

- Sending emails, messages, or calendar invites requires explicit user approval first. Save drafts by default.
- Submitting web forms, updating live CRM fields, archiving mail, moving local files, or posting to accounting software requires showing the exact change plan and waiting for a yes.
- Payments, bank transfers, and file deletions are never automatic.
- Set `approval_required: true` in frontmatter whenever the workflow includes an external write, file move, or submission after review. Set `approval_required: false` only for read-only or draft-only skills that never mutate external state.

## Folder layout and frontmatter

Place every new skill at:

```text
skills/<category-slug>/<skill-slug>/SKILL.md
```

Use lowercase kebab-case for `<skill-slug>`. Start the file with valid YAML frontmatter:

```yaml
---
name: your-skill-slug
description: One clear sentence saying when to load this skill and what it outputs.
category: Inbox & Calendar
apps: [Outlook, Local Files]
approval_required: false
---
```

Include these six sections in order:

1. `# <Human title>` (sentence case)
2. `## When to use`
3. `## Inputs & tools`
4. `## Workflow`
5. `## Guardrails & approval gate`
6. `## Output format` (include an example prompt and a concrete sample output)

## Opening a pull request

1. Fork the repository and create a branch named `add-<skill-slug>` or `fix-<skill-slug>`.
2. Add or edit your `SKILL.md` file. Keep each skill focused, typically 50 to 90 lines.
3. Test the skill with an agent on realistic sample files or a sandbox account before submitting.
4. Open a pull request describing what real workflow the skill handles and what edge cases you tested.
