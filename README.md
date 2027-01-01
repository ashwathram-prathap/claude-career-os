# claude-career-os

How I run my co-op search out of one Claude Project: applications, networking, competitions, interview prep, résumé and website.

A plain chat forgets things, and sooner or later "drafted" turns into "sent". So every thread reads the same two files, a status only moves up when there is proof (like a confirmation email), and nothing gets sent, submitted or posted unless I do it.

This is my setup with my personal details taken out. Fill in the `{{DOUBLE_BRACES}}` with yours.

## How it fits together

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

## What's in here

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

## Start here

[docs/setup.md](docs/setup.md) walks through setting it up. [ABOUT.md](ABOUT.md) explains the design and its rules.

It is a workflow, not software. It needs a Claude plan with Projects, skills, connectors and scheduled tasks, and it loses work if a session ends without writing its update file.

## License

MIT. Built by [Ashwathram Prathap](https://ashwathram.ca) with Claude.
