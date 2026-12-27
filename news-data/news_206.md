AWS Systems Manager documentation says the Explorer dashboard will leave the console on December 31, 2026. AWS will keep collecting and storing the underlying operational data as it does today. Existing Resource Data Sync configurations will continue to aggregate data across accounts and regions, and the GetOpsSummary API will remain available. The console controls for managing those syncs will move to OpsCenter.

The main trap for operations teams is a change in what a dashboard count represents. For example, the Patch Manager dashboard covers active instances in the current account and region. A team that has been tracking one patch compliance figure across several accounts should verify the scope before using that dashboard in its weekly report. AWS documents two ways to assemble a wider patch view, using Systems Manager Inventory exports or running the AWS-ExportPatchReportToS3 automation across accounts and regions.

Before December 31, pick a metric your team reads from Explorer and record which accounts, regions, and filters it covers. Query GetOpsSummary with the appropriate resource data sync and compare the result while the old dashboard is still available. Keep those scope settings alongside the report so a change in coverage is visible during the next handover.

https://docs.aws.amazon.com/us_en/systems-manager/latest/userguide/changes-to-explorer.html
