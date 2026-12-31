# Orchestrator manual (template)

Save this in the Project as `claude/15_orchestrator.md`. The coordinator (the Project's main conversation) reads it after the dashboard. It replaces a long list of single-purpose chats with one coordinator and a handful of area threads. Current state never lives here; it lives in 00 and 01.

## How it runs

- You talk to the coordinator only. It answers quick questions and logs itself, and sends real work to the matching area thread.
- One standing thread per area. Reuse it for follow-ups; start a fresh one when it gets long or has been idle for days, which is cheaper than re-reading a long thread.
- Cap the number of threads running at once. Every thread is a full session.
- Default to the mid-tier model. Keep the top model for resumes, code review, Weekly Review and high-stakes outreach. A small model is fine for logging.
- Priority when work competes: live deadlines, then sends, then applications, then practice, then builds. System-building is last.

## Who writes what

| File | Writer |
| --- | --- |
| `claude/updates/YYYY-MM-DD_<area>.md` | Any thread, at the end of a session where something changed |
| `00_dashboard`, `01_current_state` | Only the Daily HQ task, or the coordinator on "merge now". Never two writers at once, never a thread |
| Reference files (`02_` to `14_`), `claude/resumes/` | The thread that owns the area |
| Live trackers | The tracker auto-update task or the owning thread, from evidence only |
| Anything you mark by hand (e.g. an outreach sheet) | Only you |
| Archives | Nobody. Read only |

## Every thread brief contains

The goal in one line; the files and 01 sections to read; what it may not do without your yes; what to return (result, evidence, your next action under 15 minutes); the model.

## Areas

Give each area its reading list, the files it owns and the skills it uses. Keep this file about structure; dated status belongs in 00 and 01.

| Area | Does | Reads | Owns | Skills |
| --- | --- | --- | --- | --- |
| Coordinator | Logs, merges, Weekly Review, routing | 00 first, 01 by section (whole only for Weekly Review) | 00 and 01 on "merge now" | state-update |
| Applications | Applications, resumes, cover letters | Standard answers and applications in 01, resume rules, LaTeX | Resume files and history | coop-application, resume-builder, cover-letter-builder |
| Outreach | People, advice, networking | People in 01, mentor notes | Mentor notes, outreach records, networking sheet | networking-tracker, advice-intake, idea-intake |
| Interview Prep | Practice and assessments | Practice log, curriculum | Practice log | |
| Competitions | Hackathons, case and quant events, teams | Competitions in 01, opportunity calendar | Competition files and tracker | |
| Builds | Projects | The matching project row and spec | Project specs | |
| Website and public work | Site, public repos, post drafts | The site repo | Site content | personal-website, build-in-public-posts |
| Startup and research | Founder path, research | Goals in 01 | Its notes | |

Split an area (e.g. a flagship engineering project) only when it needs its own long-running context.

Two rules worth writing into the area notes:
- **Interview Prep** never hands over a finished solution and never helps during a real assessment.
- **Builds** starts nothing new while the day's sends are undone.

## Scheduled tasks

| Task | When | Writes |
| --- | --- | --- |
| Daily HQ auto-merge | Daily, early morning | 00, 01, `claude/updates/` |
| Morning to-do list | Daily, morning | Nothing |
| Co-op inbox watch | Several times a day | Gmail drafts only |
| Tracker auto-update | Twice daily | Live trackers, one update file |
| Content sync (optional) | Daily, evening | A content folder |
| Networking research batch | Twice weekly | Networking sheet |
| Opportunity Radar | Weekly | Nothing |
| Weekly Review reminder | Weekly | Nothing |
