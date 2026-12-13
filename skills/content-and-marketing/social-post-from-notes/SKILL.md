---
name: social-post-from-notes
description: Turn raw founder voice notes, meeting memos, or local Markdown scratchpads into crisp LinkedIn and X post drafts without AI cliches.
category: Content & Marketing
apps: [Local Files, Markdown, LinkedIn, X]
approval_required: true
---

# Social post from notes

## When to use

Use this skill when you have messy voice-note transcripts, bullet points from a customer call, or a rough lesson written in your Space, and you want 1 or 2 sharp social drafts in your actual voice rather than stiff corporate copy.

Example prompt:
```text
Read ./notes/2026-12-12-invoice-bug-lesson.md and ./marketing/voice-samples.md, then draft one LinkedIn post and one short X post into ./marketing/social/2026-12-13-drafts.md.
```

## Inputs & tools

- Raw source note (`.md` or `.txt`): founder memo, voice transcript, or lesson learned with at least one concrete detail, number, or event.
- Optional voice sample file (`./marketing/voice-samples.md`) holding 5 to 10 past posts written by the founder to calibrate sentence length, openings, and phrasing.
- Local Markdown file writer for saving drafts.

## Workflow

1. Read the source note and pull out the single specific observation worth sharing. If the note contains three unrelated topics, ask which one to post or split them into separate drafts instead of cramming all three together.
2. Read `voice-samples.md` (if present) and note how the author actually opens a post, how long their paragraphs are, and whether they use contractions or casual phrasing. Match that natural rhythm; do not upgrade their vocabulary.
3. Draft the LinkedIn post (120 to 250 words) and the X post (under 270 characters, or a tight 2 to 3 post thread only if the story actually needs it):
   - Open directly with the concrete event, mistake, or number. Skip throat-clearing openers ("Unpopular opinion:", "Here is what nobody tells you about...").
   - Use plain nouns and active verbs. Keep one clear idea per short paragraph.
   - End cleanly when the point is made. Do not tack on a forced engagement question ("What do you think? Comment below!") or a dramatic one-line slogan.
4. Run a strict edit pass before saving:
   - Remove every em-dash, hashtag stack, emoji bullet, false reframe ("It is not X, it is Y"), and corporate hype buzzword.
   - Verify every fact, date, and number matches the raw note exactly. Never invent a customer quote, metric, or backstory.
5. Save the drafts to `./marketing/social/<yyyy-mm-dd>-<slug>.md` and display them directly in chat for review.

## Guardrails & approval gate

- Never publish, schedule, or reply on LinkedIn, X, or any other social account without explicit human approval on the final exact wording.
- Never include private customer names, internal revenue figures, or unannounced product details unless the raw note explicitly marks them public.
- If the raw note is too thin or vague to say anything specific, stop and ask 2 concrete questions instead of padding the post with filler.

## Output format

```markdown
Drafts saved: ./marketing/social/2026-12-13-invoice-bug.md

LinkedIn draft (168 words):
Last Tuesday our billing script sent a reminder for an invoice the client had already paid by bank wire two hours earlier.
...

X draft (214 chars):
Our billing automation chased a client who had already paid by wire two hours earlier. Now every overdue reminder checks bank feeds and pauses for a 5-second human click before sending.

Want to edit either draft, or approve for posting?
```
