# Weekly Review reminder

**Schedule:** weekly (e.g. Sundays `47 17 * * 0`). **Connectors:** none needed.

```
Scheduled reminder for {{OWNER}}. Timezone {{TIMEZONE}}. Do not read, write, send or change anything.

Send exactly one short message:

"Weekly Review time. Open the Weekly Review chat in the career Project and say 'run the review'. Have ready: applications submitted, messages sent, practice hours, project milestone status, loops closed vs opened."

During exams ({{EXAM_DATES}}) send instead: "Exams. Weekly Review is paused until {{DATE}}."
```

The Weekly Review chat itself reads 01 whole, grades the week against the daily quotas (PASS / F per quota, with numbers), recomputes the checkpoint status, applies kills, and writes the new Top 5 into its update file for Daily HQ to merge.
