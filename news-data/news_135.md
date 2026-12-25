Inngest released version 1.60.0 on December 24. Its GitHub release notes describe an optional ClickHouse backend for workflow traces and analytics. Both the development server and the self-hosted server expose ClickHouse flags. The development server can use the backend to serve experiment data through API v2 and score time series through GraphQL.

The implementation keeps the existing DuckDB option. The two backends are mutually exclusive at startup. For a remote ClickHouse server or ClickHouse Cloud, the migration notes call for creating the service users ahead of time and running the schema migrations with an account that has the required access management privilege. The release notes also specify which database user to use for the read-only connection.

A useful first test is to send the same small batch of events to two isolated deployments, with a successful run and a run that retries a step. Query both over the same time range and compare event IDs, attempt counts and trace visibility. Then measure how long each backend takes to expose a newly completed run. That checks both the completeness of the analytics data and how quickly it becomes useful during an incident.

https://github.com/inngest/inngest/releases/tag/v1.60.0
