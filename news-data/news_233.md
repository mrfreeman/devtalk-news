Microsoft highlighted a public preview on December 28 that brings SQL Server migrations to Azure SQL Database Hyperscale into SQL Server Management Studio. The SSMS release notes list the wizard in version 22.13.2, published on December 16. The workflow can assess the source databases, flag compatibility issues and import selected databases into a new or existing Hyperscale elastic pool.

Microsoft Learn says the preview must be enabled in SSMS and requires the Hybrid and Migration workload, sysadmin permissions on the source, and access to the Azure resources. The wizard can move up to 25 databases using BACPAC files. Microsoft recommends Azure Database Migration Service for databases larger than 200 GB. The export calls for a planned pause in source writes.

For an application with a tight cutover window, rehearse the export and import on a representative copy. Time the entire interval from pausing writes to validating the target and reconnecting a test client. Include a check that a normal application account can read and write as expected. A readiness report can flag compatibility problems early, but the rehearsal gives you a downtime estimate for your own workload.

https://learn.microsoft.com/en-us/ssms/migrate/upgrade-to-azure-sql-hyperscale
