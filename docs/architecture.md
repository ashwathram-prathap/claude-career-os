# Architecture

## Files

| File | Written by | Read by | Purpose |
| --- | --- | --- | --- |
| `claude/00_dashboard.md` | Daily HQ only | Every chat, first | One-screen view: goals, top 5, open loops with age, 7 to 14 day deadlines, chats and models, live trackers, Not Now, decisions with dates |
| `01_current_state.md` | Daily HQ only | Searched by section; read whole only by Weekly Review and Daily HQ | Source of truth: who I am, goals and checkpoints, standard application answers, applications, competitions, things in progress, people, missing facts, next actions, dated log |
| `claude/updates/YYYY-MM-DD_<chat>.md` | Any working chat (state-update skill) | Daily HQ; any chat checking for newer facts | What changed in one session |
| `claude/updates/merged/` | Daily HQ | Rarely | Archive of merged update files |
| Numbered reference files (`02_` to `14_`) | The chat that owns each | As needed | Mentor notes, resume LaTeX, outreach records, website code, competitions, project specs, opportunity calendar |
| `90_`+ archives | Nobody | Rarely | Old snapshots. Never treated as current |

## Why working chats never edit 00 or 01

1. **Cache.** Every Project file change invalidates the prompt cache for every chat in the Project. One merge a day means one invalidation a day instead of dozens.
2. **Conflicts.** Two chats editing 01 at once overwrite each other. Append-only update files can't collide.
3. **Audit.** Every change to the source of truth has a dated file behind it, with evidence.

## The update file

```
# Update: <chat name>, <YYYY-MM-DD HH:MM> <TZ>
## Changed
## Applications submitted (evidence)
## Messages sent (evidence)
## Commitments to others
## Next actions
## Missing facts
```

Every heading stays, with "None" under an empty one. Unsent drafts go in full under Changed so nothing is lost when a chat is deleted. A second session of the same chat on the same day appends to that day's file.

## The merge (Daily HQ)

1. Read 00, then every unmerged update file, oldest first.
2. Pull evidence (read-only): Gmail sent folder and new career mail, Calendar for the next 14 days, the school calendar.
3. Apply changes to 01 in one write. Later corrections retire earlier claims everywhere.
4. Recompute every open loop's age from its Since date. A loop closes only with evidence or the owner's statement.
5. Refresh 00 in one write, with a "Refreshed:" line naming what was merged and which sources were checked.
6. Move each merged file to `claude/updates/merged/`.

## Conflict order

The owner's latest message, then the newest relevant update file, then 01, then everything else.

## Evidence ladder

```
researched lead -> drafted -> sent -> replied -> conversation completed
                                    \-> applied (receipt or owner's confirmation)
```

- Drafted is not sent. Filled is not submitted. A referral promise is not an application.
- Evidence means a confirmation email, a success page, a sent-folder entry, or the owner's own statement (labelled as such, with the date).
- Before any submit, search Gmail for that company's confirmation email. Stale "filled, not submitted" records are how duplicate applications happen.

## Standing chats and models

Each recurring job gets its own chat with an assigned model. Example routing:

| Chat | Model tier |
| --- | --- |
| Daily HQ | Mid |
| Weekly Review | Top |
| Applications | Mid |
| Outreach and Networking | Mid (top for high-stakes messages) |
| Advice Inbox | Mid |
| Resume | Top |
| Cover Letters | Mid |
| Website | Mid |
| Project build (e.g. a flagship engineering project) | Top |
| Interview Prep | Mid |
| Teams and Competitions | Mid |
| Quick Log | Small |

Skills like advice-intake and idea-intake rate each task by ROI and, for high-ROI items, produce a ready-to-paste handoff prompt for the standing chat that should do the work.

## Scheduled tasks

All read-only toward the outside world: none send, submit, post or accept. The only writes allowed are to Project files or trackers each task explicitly owns, and Gmail drafts where stated.

| Task | Cadence | Job |
| --- | --- | --- |
| Daily HQ auto-merge | Daily, early morning | The merge above |
| Morning to-do list | Daily | Six actions, overdue loops, deadlines, new mail, what closed yesterday |
| Tracker auto-update | Twice daily | Mark applications and competitions from Gmail receipts and update files, idempotently |
| Inbox chaser | Several times a day | Morning quota grade; later runs post only when something changed; drafts replies, never sends |
| Opportunity Radar | Weekly | Verified hackathons, competitions, programs, co-op windows with eligibility and deadlines |
| Networking research batch | Twice weekly | Research target companies, value ideas, contacts and draft messages into the Sheet |
| Weekly Review reminder | Weekly | One-line nudge to run the review |

Pick minutes off the hour (e.g. 7:31, 6:51) so runs don't queue behind everyone else's top-of-hour jobs.
