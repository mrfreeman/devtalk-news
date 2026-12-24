Google Cloud made Cloud Data Fusion 6.11.2 generally available on December 23. According to the Cloud Data Fusion release notes, the upgrade turns on role-based access control for Basic, Developer and Enterprise instances. It applies even to instances where RBAC was previously disabled. After the upgrade, users and automation can perform only the actions their roles permit.

Grant the required roles before upgrading. An instance with RBAC disabled is absent from the Permissions page in the Google Cloud console, so Google's upgrade guide directs teams to use the Google Cloud CLI or REST API for those grants. Google also tells teams to stop running pipelines, suspend schedules and disable upstream triggers. A pipeline left active during the upgrade can stay marked as running and leave its Spark cluster up.

For a scheduled pipeline that writes to BigQuery, test the upgrade on a staging instance with the same role assignments. Use the usual operator identity to start a run and check its status, then verify that the runtime service account can still write to the destination. If developers use Wrangler or preview data, test those actions separately. Version 6.11.2 supports namespace service accounts for design-time data access in every edition, and pipeline execution uses its own configured service account.

Restore schedules and triggers after a test run completes through the normal identities. A successful run by an administrator can leave a role assignment problem hidden until the next scheduled execution.

https://docs.cloud.google.com/data-fusion/docs/release-notes
