# Weekly Review reminder

**Schedule:** weekly (e.g. Sundays `47 17 * * 0`). **Connectors:** none needed.

```
Scheduled reminder for {{OWNER}}. Timezone {{TIMEZONE}}. The owner is not watching; do not ask questions. Do not read files, change or send anything else.

Post exactly this one short message with the post_message tool (plain text output is not delivered):

"Weekly Review time. In the career Project chat, say 'run the review'. Have ready: applications submitted, messages sent, practice hours, project milestone status, loops closed vs opened."

During exams ({{EXAM_DATES}}) send instead: "Exams. Weekly Review is paused until {{DATE}}."
```

The coordinator then reads 01 whole, grades the week against the daily quotas (PASS / F per quota, with numbers), recomputes the checkpoint status, applies kills, and writes the new Top 3 into its update file for Daily HQ to merge.
