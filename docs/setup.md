# Setup

Rough order. Expect an evening to get the skeleton running and a week of use before it feels natural.

1. **Create a Claude Project** (e.g. "Co-op") and paste [`project-instructions.md`](../project-instructions.md) into its instructions with your placeholders filled.
2. **Add the files** from [`templates/`](../templates), plus [`orchestrator.md`](orchestrator.md):
   - `claude/00_dashboard.md`
   - `01_current_state.md`
   - `claude/15_orchestrator.md`
   - `claude/updates/README.md` and `claude/updates/merged/README.md`
   Fill section 1 (who you are) and section 3 (standard application answers) of 01 first; those save the most re-typing.
3. **Add your reference files** as you need them: resume LaTeX, mentor notes, outreach records.
4. **Install the skills** from [`skills/`](../skills). Replace the placeholders in each SKILL.md (name, standing rules, fact bank) and match the area names to yours. `state-update` is the one to install first.
5. **Connect apps** you want used as evidence: Gmail, Google Calendar, Google Sheets, and your school calendar (e.g. Notion). Create Gmail labels `Career/Confirmations`, `Career/Rejections`, `Career/OAs`, `Career/Replies`.
6. **Start area threads** as work shows up. Don't create all of them on day one.
7. **Create scheduled tasks** from [`scheduled-tasks/`](../scheduled-tasks). Start with Daily HQ and the morning to-do list. Fill every placeholder, and keep the limits on what each task may write. Check the first run of each.
8. **Live trackers** (optional): an application board, a competition tracker, a networking Google Sheet. Put their links in 00 and 01.

## Daily loop

- Morning: read the to-do digest. Do the sends and applications first.
- During the day: tell the coordinator what you need. "log ..." records something without opening a thread.
- Daily HQ merges first thing; "merge now" does it on demand.
- Sunday: "run the review" grades the week against quotas and resets the top 3.

## When you change the system

Scheduled task prompts carry file paths and tool names. After moving files or changing how the Project works, read every task prompt again and check its next run.

## Privacy

Your 01 file will hold your address, contacts' emails, application statuses and form answers. Keep the Project private. If you publish your own version of this system, publish the structure, never the state files or the live task prompts.
