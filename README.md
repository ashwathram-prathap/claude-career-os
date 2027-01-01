# claude-career-os

A career operating system built on a single Claude Project: co-op and internship applications, networking, competitions, interview prep, resume and website, and the path to founding a startup, run as one coordinator, a handful of area threads, skills and scheduled tasks that share one source of truth.

I built and run this for my own co-op search as a CS + BBA double degree student at Waterloo and Laurier. This repo is the system with my personal data stripped out, so anyone can copy the structure. Everything in `{{DOUBLE_BRACES}}` is a placeholder for your own facts.

## Why it exists

A job search is dozens of open loops at once: applications, recruiter threads, referrals, assessments, hackathons, projects that need to ship. Plain chat loses state between conversations and quietly upgrades "drafted" to "sent". This setup fixes three things:

1. **One source of truth.** Every thread reads the same two files instead of re-asking for background.
2. **Evidence over vibes.** A status only moves up the ladder (researched, drafted, sent, replied, applied) with a receipt: a confirmation email, a sent-folder entry, or the owner's explicit statement.
3. **Nothing goes out without a human.** Claude drafts; the owner sends, submits, posts and accepts. No scheduled task sends, submits or posts anything; some write drafts or update your own trackers.

## How it works

```mermaid
flowchart LR
    Me((Owner)) <--> C[Coordinator]
    subgraph Area threads
      A[Applications]
      O[Outreach]
      I[Interview Prep]
      B[Builds]
      X[...]
    end
    C --> A & O & I & B & X
    A & O & I & B & X -->|state-update skill| U[claude/updates/YYYY-MM-DD_area.md]
    U -->|Daily HQ merges| S[01_current_state.md]
    S -->|refresh| D[claude/00_dashboard.md]
    U -->|archived| M[claude/updates/merged/]
    D -->|read first| C
    G[(Gmail / Calendar / Notion)] -.evidence, read-only.-> S
    T[Scheduled tasks] -.digests and drafts.-> Me
```

- **Coordinator**: the Project's main conversation. It answers quick questions, logs, and hands real work to the thread for that area.
- **`claude/00_dashboard.md`**: one screen. Goals, the top 3, open loops with their age, deadlines, areas and models, live tracker links, a Not Now list. Everyone reads it first.
- **`01_current_state.md`**: the detailed source of truth. Threads read only the section they need.
- **`claude/updates/`**: threads never edit 00 or 01. They write one small dated update file. Daily HQ merges them into 01 once a day, refreshes 00, logs the merge and archives the files.
- **Conflict order**: the owner's latest message, then the newest update file, then 01, then everything else.

Full detail: [docs/architecture.md](docs/architecture.md).

## What's in the repo

| Path | What it is |
| --- | --- |
| [`project-instructions.md`](project-instructions.md) | The Project's custom instructions, templated |
| [`docs/architecture.md`](docs/architecture.md) | Coordinator and threads, state flow, evidence ladder, model routing |
| [`docs/orchestrator.md`](docs/orchestrator.md) | The coordinator's manual: areas, file ownership, thread briefs |
| [`docs/setup.md`](docs/setup.md) | How to stand this up in your own Claude account |
| [`templates/`](templates) | Skeletons for 00, 01 and the updates folder READMEs |
| [`skills/`](skills) | Nine custom skills (SKILL.md each) |
| [`scheduled-tasks/`](scheduled-tasks) | Prompts for the recurring tasks: Daily HQ merge, morning to-do, inbox watch, tracker auto-update, opportunity radar, networking research, weekly review reminder, content sync |

### Skills

| Skill | Job |
| --- | --- |
| `state-update` | Writes the end-of-session update file, one per area per day, that Daily HQ merges |
| `coop-application` | Finds, vets and prepares an application: real posting, eligibility, referral first, tailored materials, honest status |
| `resume-builder` | Edits and tailors a one-page LaTeX resume under standing rules, with compile and spillover checks |
| `cover-letter-builder` | One tailored cover letter per role, only when it's worth writing |
| `networking-tracker` | Logs networking notes into a Google Sheet with contacts, conversations, follow-ups and opportunities |
| `advice-intake` | Turns advice from mentors into a record, dated tasks, conflicts with earlier advice, and proposed plan changes |
| `idea-intake` | Logs other people's projects and wins, extracts the mechanism, and decides what (usually nothing) to act on |
| `build-in-public-posts` | Drafts X and LinkedIn posts from finished, evidenced work only |
| `personal-website` | Builds and edits a plain HTML/CSS site on GitHub Pages with a custom domain, beginner-friendly |

## Design rules that made the difference

- **Exposure work first.** Sends, applications and code review come before planning, trackers or system-building. Building a better system is the easiest way to avoid doing the scary thing.
- **No open loop older than 48 hours.** Daily HQ recomputes every loop's age from its start date and names the overdue ones.
- **Every next action starts in under 15 minutes,** begins with a verb and names a person or file.
- **Kill lists are as important as to-do lists.** Killed items are recorded so no thread resurrects them.
- **Blunt by default.** The instructions ask Claude to grade the week against quotas and say plainly when it's off pace.
- **Model routing and thread limits.** The mid-tier model by default, the top one only for resumes, code review, the Weekly Review and high-stakes outreach. A cap on threads running at once keeps usage in check.
- **Hard truthfulness rules.** Never invent numbers, links, results, work authorization or personal contributions; team results stay credited to the team.

## Limits

- This is a workflow, not software. It depends on Claude Projects, skills, connectors (Gmail, Calendar, Sheets, Notion) and scheduled tasks being available on your plan.
- Daily HQ's merge is only as good as the update files. A session that ends without writing one loses its work.
- Live trackers (application board, competition tracker, networking sheet) are the record for their own data; the files hold summaries.

## License

MIT. Built by [Ashwathram Prathap](https://ashwathram.ca) with Claude.
