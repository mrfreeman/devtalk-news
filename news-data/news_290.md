On January 1, 2027, GitHub will apply a rolling 24-month limit to the REST endpoints that return detailed billing usage reports, according to an announcement in the GitHub Changelog on December 2. The change covers user and organization accounts on every plan and GitHub Enterprise Cloud customers, including those using data residency. GitHub says to export records older than 24 months before the change takes effect.

An organization can use the year and month filters to export its history in monthly batches. GitHub Docs shows that detailed reports can include the date, product, SKU, usage quantity, billed amount and repository. Keeping those fields in the archive lets a team rebuild monthly totals even if it later changes how it groups costs.

For a dashboard that compares three years of Actions usage, check that every expected month exists in the archive and reconcile one completed month against an existing report. Keep a record of which months were successfully collected. That lets the dashboard show a gap when a month is missing and still report zero for months with no usage.

https://blog.github.com/changelog/2026-12-02-billing-usage-report-api-limited-to-the-past-24-months/
