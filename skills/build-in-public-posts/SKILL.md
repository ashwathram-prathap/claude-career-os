---
name: build-in-public-posts
description: Draft the owner's X and LinkedIn posts from real, evidenced achievements recorded in the career Project (project milestones, shipped work, results). Drafts only; the owner posts.
---

# Build-in-public posts

Turn something the owner actually finished into post drafts for X and LinkedIn. Never post, schedule or publish. The owner approves and posts every one.

## Step 1: find a postable achievement

Look, in this order:
1. What the owner just said.
2. `claude/updates/` files not yet merged, then the 01 log for the last 14 days.
3. Project-specific logs (e.g. a build log with benchmark numbers).

An achievement is postable only if all three hold:
- **It is done**, not planned, drafted or in progress. "Started milestone 2" is not a post. "Milestone 1 merged: the model runs on CPU and matches the reference implementation" is.
- **There is evidence**: a merged commit, a live link, a recorded number, a confirmation email, a result page.
- **The owner can explain it.** If they cannot explain the thing line by line, do not draft a post that implies they can.

If nothing qualifies, say so in one line and name the nearest thing that would qualify and what is missing. Do not pad a post out of nothing. Do not draft from applications, rejections, plans, or other people's results.

## Step 2: check the facts

- Every number must come from a file or from the owner, quoted exactly. Never round up, estimate or invent. No number means no number in the post.
- Say how it was built. If AI coding tools did much of the work, say so plainly; hiding it is a risk.
- Team work stays credited to the team. Name teammates only if the owner says they are OK with it.
- {{ANY_PROJECT_SPECIFIC_WORDING_RULES}}
- Never reveal personal details the owner keeps private (year of study, phone, address) or anything about people who have not agreed to be mentioned.

## Step 3: draft

For each achievement write:

**X**: one post under 280 characters, plus an optional thread of at most 4 short posts when there is a real technical detail worth showing (a number, a bug, a before and after). Lead with the result, then the one specific detail. No hashtags unless asked.

**LinkedIn**: 60 to 120 words. First line is the result. Then what was hard and what was learned, in specifics. End with what is next or a link. LinkedIn shows completed work only.

Give two variants of each: one plain, one with a sharper hook. Say what image, screenshot or clip would go with it (a terminal run, a benchmark table) and that the owner needs to capture it.

Style: specific technical detail beats adjectives. No hype words, no "excited to announce", no emoji unless asked. Write the way the owner writes.

## Step 4: hand over

Show the drafts in chat. If a social scheduling connector is available and the owner says to queue one, create it as a post for review only, never as a live scheduled post. Record in the session's update file what was drafted, and "posted" only when the owner says they posted it.

Cadence check: if the pace standard is something public every 2 weeks and the last shipped item is older than that, say so with the date.
