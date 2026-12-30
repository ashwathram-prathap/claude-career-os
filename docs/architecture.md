# Architecture

## Coordinator and area threads

One Claude Project. Its main conversation is the coordinator; each area of the work (applications, outreach, interview prep, competitions, builds, website, startup and research) has one standing thread. You talk to the coordinator, and it hands real work to the thread that owns it. Rules and ownership are in [orchestrator.md](orchestrator.md).

## Files

| File | Written by | Read by | Purpose |
| --- | --- | --- | --- |
| `claude/00_dashboard.md` | Daily HQ, or the coordinator on "merge now" | Everyone, first | One-screen view: goals, top 3, open loops with age, deadlines, areas and models, live trackers, Not Now, decisions with dates |
| `01_current_state.md` | Same as 00 | By section; whole only for Weekly Review | Source of truth: who I am, goals and checkpoints, standard application answers, applications, competitions, things in progress, people, missing facts, next actions, dated log |
| `claude/15_orchestrator.md` | You and the coordinator | Coordinator | Areas, file ownership, thread briefs |
| `claude/updates/YYYY-MM-DD_<area>.md` | Any thread (state-update skill) | Daily HQ; anyone checking for newer facts | What changed in one session |
| `claude/updates/merged/` | Daily HQ | Rarely | Archive of merged update files |
| Numbered reference files (`02_` to `14_`) | The thread that owns each | As needed | Mentor notes, resume LaTeX, outreach records, competitions, project specs, opportunity calendar |
| `90_`+ archives | Nobody | Rarely | Old snapshots. Never treated as current |

## Why threads never edit 00 or 01

1. **Conflicts.** Two writers on 01 overwrite each other. Append-only update files can't collide.
2. **Audit.** Every change to the source of truth has a dated file behind it, with evidence.
3. **Cost.** A thread reads the small dashboard and one section of 01 instead of the whole history.

## The update file

```
# Update: <area>, <YYYY-MM-DD HH:MM> <TZ>
## Changed
## Applications submitted (evidence)
## Messages sent (evidence)
## Commitments to others
## Next actions
## Missing facts
```

Every heading stays, with "None" under an empty one. Unsent drafts go in full under Changed so nothing is lost when a thread is closed. A second session in the same area on the same day appends to that day's file.

## The merge (Daily HQ)

1. Read 00, then every unmerged update file, oldest first.
2. Pull evidence (read-only): Gmail sent folder and new career mail, Calendar for the next 14 days, the school calendar.
3. Make targeted edits to 01. Later corrections retire earlier claims everywhere.
4. Recompute every open loop's age from its Since date. A loop closes only with evidence or the owner's statement.
5. Edit 00, with a "Refreshed:" line naming what was merged and which sources were checked.
6. Check the edits landed, then move each merged file to `claude/updates/merged/`. Never delete one.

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

## Model routing

| Work | Model tier |
| --- | --- |
| Resumes, code review, Weekly Review, high-stakes outreach | Top |
| Everything else | Mid |
| Logging | Small is fine |

Skills like advice-intake and idea-intake rate each task by ROI and, for high-ROI items, write a ready-to-paste brief for the area thread that should do the work.

## Scheduled tasks

None of them send, submit, post or accept anything. The only writes allowed are to Project files, trackers or a folder that a task explicitly owns, and Gmail drafts where stated.

| Task | Cadence | Job |
| --- | --- | --- |
| Daily HQ auto-merge | Daily, early morning | The merge above |
| Morning to-do list | Daily | Yesterday's quota count, up to six actions, overdue loops, deadlines, new mail |
| Co-op inbox watch | Several times a day | Posts only when there is something new; drafts replies, never sends |
| Tracker auto-update | Twice daily | Mark applications and competitions from Gmail receipts and update files, idempotently |
| Content sync (optional) | Daily | Copy public-safe build news into a content folder |
| Opportunity Radar | Weekly | Verified hackathons, competitions, programs, co-op windows with eligibility and deadlines |
| Networking research batch | Twice weekly | Research target companies, value ideas, contacts and draft messages into a Sheet |
| Weekly Review reminder | Weekly | One-line nudge to say "run the review" |

Pick minutes off the hour (e.g. 7:31, 6:51) so runs don't queue behind everyone else's top-of-hour jobs. A scheduled run has no chat to print into, so each prompt says to post its output with the message tool.
