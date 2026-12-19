# claude/updates/

One file per chat per session: `claude/updates/YYYY-MM-DD_<chat-name>.md`. Files here are NOT yet merged into 01 and are newer than 01. Working chats write here and never edit 00 or 01.

Daily HQ merges every file here into 01 in one write, refreshes 00, adds a dated entry to the 01 log, then moves each merged file to `claude/updates/merged/` (write it there, delete it here).

## Template (copy exactly; leave a section as "None" rather than deleting it)

```
# Update: <chat name>, <YYYY-MM-DD HH:MM> <TZ>
## Changed
## Applications submitted (evidence)
## Messages sent (evidence)
## Commitments to others
## Next actions
## Missing facts
```

Rules
- Evidence means a confirmation email, a success page, a sent-folder entry, or the owner's own statement (say which, with the date).
- Drafted is not sent. Filled is not submitted. Never upgrade a status without evidence.
- Unsent drafts go in full under Changed, so nothing is lost when a chat is deleted.
- A second session of the same chat on the same day appends to that day's file.
