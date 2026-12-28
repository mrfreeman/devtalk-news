OpenClaw published version 2026.12.22 on December 28. The project's GitHub release notes list a fix for recurring automations that could disappear during Gateway startup. With cron.skipMissedJobs enabled, the scheduler could advance a job to its next occurrence even if it came due after the cron service had already started initializing. The job left no run record.

The fix distinguishes startup from downtime. A recurring job with a saved deadline inside the startup window joins the startup queue. A deadline from before the cron service began initializing still advances to the next scheduled occurrence when the skip setting is enabled.

For a staging check, schedule a harmless recurring job and restart the Gateway so its deadline lands between cron initialization and scheduler readiness. Check the run history for that occurrence, then restart again and check that it appears only once. If the job sends a webhook, check the receiver separately. A scheduler record tells you the job ran, while the receiver's log tells you whether the delivery arrived.

https://github.com/openclaw/openclaw/releases/tag/v2026.12.22
