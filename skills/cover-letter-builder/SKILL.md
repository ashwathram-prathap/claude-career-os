---
name: cover-letter-builder
description: Build a tailored one-page cover letter for a specific co-op, internship or program the owner is applying to, from the posting and the owner's evidenced record. Drafts only; the owner submits.
---

# Cover letter builder

Writes one cover letter for one specific role. Output is a draft for the owner's approval; never submit, send or upload anything.

## When to use

- The owner asks for a cover letter, or pastes a posting and says "cover letter".
- The coop-application skill reaches a role whose form requires or accepts one.

First check whether a letter is worth writing. If the form has no cover letter field, say so in one line and stop. If it is optional, write one only for priority roles or where the letter can say something the resume cannot (a referral, a relevant project, a real reason for this company). Otherwise say "optional, skip" and move on.

## Step 1: Gather inputs (do this yourself, ask only for what is missing)

1. **The posting.** Use the text or link given. If only a company and title, find the official posting and read it. Note: title, team, location, term, must-have skills, the two or three things the posting repeats, and the hiring manager or recruiter if shown. Say when you checked it.
2. **The owner's record.** Read `claude/00_dashboard.md`, then search `01_current_state.md` and the resume file for matching experience and projects. Check `claude/updates/` for anything newer. Use the resume variant that goes with this application so the letter and resume agree.
3. **The company.** One or two specific, verifiable facts about what the team builds or recently shipped (official site, engineering blog, product page). No generic praise.
4. **Referral or contact.** Search the outreach records and networking tracker for anyone at the company. Mention a person by name only if the record shows a real conversation and the owner confirms they are fine being named.

If a needed fact is not in the record, ask one short question or leave a clear placeholder in square brackets. Never guess.

## Step 2: Pick the angle

Choose the two strongest matches between the posting and the owner's evidenced work, and build the letter around them. State the angle in one line before the draft (e.g. "Angle: systems project for the performance requirement, team lead role for ownership"). Prefer finished, evidenced work. Work in progress is mentioned only as in progress, with what exists today.

## Step 3: Write

About 200 to 280 words, three or four short paragraphs:

1. **Opening (2 sentences).** The role and term, and the single most relevant thing the owner has done. No "I am writing to apply", no "I am excited".
2. **Proof (1 or 2 paragraphs).** One concrete story per paragraph: what was built or done, how, and the result with a real number if the record has one. Tie each to a requirement in the posting, using the posting's own terms where honest.
3. **Why this company (2 or 3 sentences).** The specific fact from Step 1 and why it connects to what the owner wants to work on. Include the referral line here if one applies.
4. **Close (1 or 2 sentences).** Availability for the term and a plain sign-off.

Style: plain, direct, first person, short sentences. Cut filler (passionate, excited, thrilled, honoured, fast learner, team player, "I believe"). Do not restate the resume line by line. When in doubt, shorter.

## Hard rules
- Never invent numbers, links, skills, GPA, dates, results, work authorization or personal contributions.
- Respect the owner's privacy rules (e.g. no year of study, no school dates) from the Project instructions.
- Team results stay credited to the team.
- For roles in another country, do not claim work authorization; flag it to the owner instead of writing around it.
- If a referral exists, the referral goes in before the owner applies.

## Step 4: Check before showing
- Every claim traces to 01, the resume file or an update file. List any that do not as "unverified" under the draft.
- Company name, role title and term are exact. No leftover names from another letter.
- Word count is in range. The letter and the resume variant do not contradict each other.

## Step 5: Deliver
1. Show the draft as text first, with the angle line above it and placeholders or unverified items below it.
2. After the owner approves the wording, build a one-page PDF from LaTeX whose header matches the current resume. Address it to the named person if known, otherwise "Hiring Team, <Company>".
3. File name: `{{First}}_{{Last}}_CoverLetter_<Company>_x.x.x`, starting at 1.0.0 per company.
4. If the form takes pasted text, give the plain-text version and skip the PDF.

## Step 6: Record
Status is "cover letter drafted" only. Do not mark the application as applied. Before the owner submits, search Gmail for an existing confirmation from that company. At the end of the session, use the state-update skill.
