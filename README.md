# ReachOutHire

A job-search skill for reaching hiring teams directly instead of cold-applying. Give it a job posting, requisition ID, list of applications, or a lab or team name. It checks the posting is still open, finds the PI or hiring manager and people in the group, maps fit and gaps honestly, drafts short "gap and how I can help" emails and LinkedIn notes, plans send times, and preps and follows up on coffee chats.

The approach comes from advice by a data analyst at a large academic medical center: big hospital systems often post roles publicly even when an internal candidate exists, a posting can draw thousands of applications in a week, and emailing the PI, lab admin, or a postdoc directly works far better than applying cold.

## Files

- `SKILL.md`: the full instructions. This is the skill.

## Using it

**Claude (claude.ai or Claude Code):** add `SKILL.md` as a skill. Run it with `/reachouthire` followed by a posting link, job ID, or pasted posting.

**Other AI assistants:** paste the contents of `SKILL.md` (without the frontmatter block at the top) into the assistant's custom instructions, system prompt, or a project/GPT instruction field. Then give it a posting and ask it to run ReachOutHire.

For best results, also give the assistant your resume and the cover letter you used for the application. The skill only writes claims it can trace to your own materials.

## Ground rules it follows

- Never says you applied unless you confirm it.
- Verifies every name, title, and email on an official page; marks guessed emails as unverified.
- Labels AI-assisted work as AI-assisted.
- Writes plainly, with no buzzwords or dashes.
- Drafts only; you send.
