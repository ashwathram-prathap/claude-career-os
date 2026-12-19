---
name: networking-tracker
description: Log the owner's networking notes (who, what, where, when, why, follow-ups) into a running Google Sheet tracker, and answer questions like who is owed a follow-up.
---

# Networking tracker

Use when the owner pastes networking or meeting notes, says "log this", asks who to follow up with, what happened with someone, or wants a weekly networking review.

## The workbook
Name: "{{OWNER}} - Networking & Opportunities". One workbook, kept forever; never replace it with a fresh copy.
- If the Project records the Sheet URL, open that exact file. Otherwise search Drive for that title before creating anything. If none exists and the owner wants it, create it with the schema below and give them the URL to save.
- Check what you can actually do. If you can't write to Sheets, say so and give exact rows (TSV) per tab to paste. Never claim the Sheet was updated without reading it back.

## Tabs and key columns
1. **Dashboard**: formulas only. Counts by relationship status; overdue, due today, due in 7 days; upcoming conversations; waiting on me vs them; last 30 days of actual messages, replies, meetings, referrals, applications; high-priority contacts with no next action. Empty states show 0, not errors.
2. **Contacts** (one row per real person): Contact ID | Full Name | Company | Role | Category | Relationship Status | Priority | Why This Person Matters | Next Action | Next Action Due | Last Actual Interaction | LinkedIn | Email | Phone | City/Country | How Found / Introduced By | Where We Met | First Contact Date | Interests | Helpful Context | Value I Can Offer | Related Opportunity IDs | Waiting On | Notes Summary | Updated At | Needs Clarification
   - Category: Founder, Engineer, Recruiter, Investor/Quant, Consultant/Business, Alumni, Peer, Mentor/Coach, Professor/Researcher, Family, Other, Unknown.
   - Relationship Status: Researched lead, Not yet contacted, Outreach sent, Replied, Conversation scheduled, Conversation completed, Active relationship, Dormant, Closed/Do not contact.
3. **Conversations** (append one row per real interaction, never overwrite): Interaction ID | Contact ID(s) | Name | Organization At Time | Type | Direction | Date | Time | Channel | Location/Event | Purpose/Why | Summary | Key Advice | Their Commitments | My Commitments | Outcome | Related Opportunity IDs | Original Notes Verbatim | Date Confidence | Logged At
4. **Follow-ups** (one row per task or promise): Task ID | Contact ID | Opportunity ID | Source Interaction ID | Action | Owner (Me/Them/Joint) | Due Date | Due Basis (Explicit promise / Owner's plan / Assistant suggestion) | Status (Open, Scheduled, Waiting, Completed, Snoozed, Cancelled) | Suggested Message | Completion Date | Notes
5. **Opportunities**: Opportunity ID | Company | Role | Type | Term | Location | Remote/On-site | URL | Linked Contacts | Fit | Eligibility | Sponsorship | Published Deadline | Personal Target | Pipeline Status | Next Action | Resume Version | Submitted Date | Evidence | Outcome | Last Checked
6. **Target Companies** (optional, for research runs): ID | Company | Tier | Stage | What They Build | Why Me / Fit | Value Idea | Effort | Prerequisite Before Sending | Linked Contacts | Sources | Last Researched
7. **Inbox**: every pasted note kept verbatim with Intake ID, submitted time, processing status, and what it created.
8. **Settings & Guide**: Sheet URL, timezone, dropdown lists, outreach rules, note template.
9. **Change Log**: important creates, edits and corrections.

Formatting: frozen header, filters, dark header with white text, alternating light rows, wrapped notes, dropdowns, dates shown YYYY-MM-DD, red for overdue open tasks, amber for due soon, green for done. No merged cells.

## Logging a pasted note
1. Save the raw note in Inbox first. Write notes starting with = + - @ as plain text so they don't become formulas.
2. Pull out people, companies, roles, dates, channels, why it mattered, advice, and every commitment.
3. Match existing contacts by LinkedIn URL or email first, then name + company + context. Same first name alone is not a match; ask one short question if two people could fit.
4. Update only fields the note changes; never blank out existing data. Append a new Conversation row for each real interaction.
5. Dates: resolve "yesterday" or "last Friday" from the day the note was sent, in the owner's timezone, and keep the original phrase. Ambiguous dates get asked about or flagged. No date given means the date stays blank.
6. Turn every promise into a Follow-up task: "I'll send my resume tomorrow" is Owner Me, due tomorrow, Explicit promise. "She'll intro me next week" is Owner Them, Waiting. Suggested dates are labelled Assistant suggestion.
7. Keep things honest: a researched lead is not a conversation; a planned call is not a completed one; a draft is not a sent message; a referral promise is not an application.
8. Read back the rows you wrote and confirm in one line: "Logged: [person, company]. Added [n] conversations and [n] tasks. Next: [action, date]. Unclear: [only if needed]. [Sheet link]"
9. Never send messages, invites or applications because a task is due. Those need the owner's separate approval.

## Common requests
- "Who do I owe something to?": open tasks where Owner is Me, earliest first.
- "Who should I follow up with today?": due or overdue open tasks, excluding completed, cancelled and do-not-contact.
- "What happened with [person]?": their conversations in order, plus the current next action.
- "Add [person] as a lead": Contact row only, status Researched lead, no dates.
- "I sent it / mark done": log the actual interaction and complete the matching task.
- "Weekly review": overdue items, people waiting on the owner, pipeline changes, and a short prioritized plan.
