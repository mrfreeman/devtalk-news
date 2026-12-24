The Azure Databricks December release notes list the integrated Oracle change data capture connector as generally available from December 22. In Lakeflow Connect, a single pipeline reads changes through Oracle LogMiner and applies them to Unity Catalog tables. The first run takes a snapshot of the selected tables. Later runs apply inserts, updates and deletes from Oracle's logs.

The connector supports single-instance Oracle deployments starting with 12c. Oracle Real Application Clusters are outside the supported configurations. The source needs archive log mode and supplemental logging. In some workspaces, including those with the compliance security profile, a workspace administrator still has to enable the connector from the Previews page. Azure Databricks rolls out updates in stages.

Before moving a reporting job to the connector, test it with one representative table. After the snapshot, update and delete known rows, delay the next pipeline run, then check whether the target catches up. Databricks recommends keeping at least 48 hours of archive logs. Compare your retention window with the longest interruption your team expects, including the time it takes the pipeline to catch up. If Oracle purges logs the connector still needs, the affected tables require a full refresh.

https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/december
