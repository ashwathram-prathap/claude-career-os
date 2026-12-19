---
name: state-update
description: Write the end-of-session update file for the career Project (a dated file per chat under claude/updates/) when something changed or the owner says "update".
---

# State update

Working chats in the Project never edit `00_dashboard.md` or `01_current_state.md`. They record what changed in one small update file, which Daily HQ merges into 01 once a day.

## When to run
- At the end of any session where a fact, status, draft, decision or commitment changed.
- Whenever the owner says "update", "state update" or "log it".
- Before the owner deletes a chat ("final update file"): include the full text of every unsent draft.
- If nothing changed, say so in one line and write nothing. Every Project file write slows every other chat.

## Steps
1. Work out the chat name from the chat's opening message ({{LIST_YOUR_STANDING_CHATS}}, e.g. Daily HQ, Applications, Outreach and Networking, Advice Inbox, Resume, Website, Interview Prep, Teams and Competitions, Quick Log, Weekly Review). If unclear, ask once.
2. Path: `claude/updates/YYYY-MM-DD_<chat-name-in-kebab-case>.md`, date in {{TIMEZONE}}. If that file already exists, read it and write back the old content plus the new session below it. Never overwrite an earlier session.
3. Fill the template exactly. Keep every heading; write "None" under an empty one.
4. Write the file with one project write, then show the owner the content in the chat.

## Template
```
# Update: <chat name>, <YYYY-MM-DD HH:MM> <TZ>
## Changed
## Applications submitted (evidence)
## Messages sent (evidence)
## Commitments to others
## Next actions
## Missing facts
```

## Rules for each section
- **Changed**: facts and statuses only, one line each, with the date they became true. Full text of any unsent draft that lives nowhere else. Mark Claude's opinions as "Claude's read".
- **Applications submitted**: company, role, date, and the evidence: confirmation email (date and subject), success page seen, or "owner confirmed". Filled is not submitted. Before recording a new submission, search Gmail for an earlier confirmation from that company and flag duplicates.
- **Messages sent**: person, channel, date, evidence (Gmail sent folder, or the owner's statement). Drafted is not sent. Claude never sends.
- **Commitments to others**: anything the owner now owes someone, with the date it is due.
- **Next actions**: at most 5, each doable in under 15 minutes, each starting with a verb and naming the person or file.
- **Missing facts**: only facts needed for a next action.

## Never
- Never invent numbers, links, dates, results or contributions. Unknown stays "unknown".
- Never upgrade a status without evidence.
- Never edit 00 or 01 from a working chat, and never move files to `claude/updates/merged/`. Only Daily HQ does that.
