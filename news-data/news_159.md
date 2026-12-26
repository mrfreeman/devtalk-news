Amazon RDS for SQL Server added four patch builds on December 24, according to AWS What's New. SQL Server 2017 gets CU31 plus GDR as RDS engine version 14.00.3570.2.v1, and SQL Server 2019 gets CU32 plus GDR as 15.00.4510.2.v1. SQL Server 2022 gets CU28 as 16.00.4325.4.v1, and SQL Server 2025 gets CU11 as 17.00.5065.9.v1.

Use the RDS engine version when checking eligible targets for each instance. Review pending maintenance and the automatic minor upgrade setting alongside that list. This helps establish which databases still need a scheduled change and gives you a version string to verify after the maintenance window.

For a service that writes to SQL Server, restore a recent snapshot into an isolated test instance and apply the matching build there. Replay a typical batch job and a latency-sensitive query, then check execution plans and timings. Exercise the connection pool during the update as well. If a connection drops during a write, verify that the application can recover without repeating a transaction whose outcome is uncertain.

https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-supports-latest-cumulative-update-gdr-microsoft-sql-server/
