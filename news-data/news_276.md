Databricks says it will start billing for private endpoint hours on AWS on or after January 1, 2027. Its Databricks on AWS release notes apply the change to connections from serverless compute to customer resources through services such as AWS PrivateLink. Databricks previously absorbed the hourly endpoint costs. The update adds an hourly charge alongside the existing charges for private connectivity by volume, public connectivity and egress. Billing will apply prospectively.

The cost is tied to each endpoint and its billable hours. A team that tracks only bytes transferred could miss the effect on a lightly used connection. For example, an endpoint billed for all 30 days of a month would account for 720 endpoint-hours even if the jobs that use it run for only a few minutes each day. The pricing page lists rates by cloud and region.

To estimate exposure, start with the regional network connectivity configurations in the Databricks account console. Each can apply its endpoint rules to several workspaces. Map endpoints to the jobs and workspaces that use them, then count each endpoint once and track transfer volume separately. This makes it possible to reconcile the hourly charge with the first bill that includes it.

https://docs.databricks.com/aws/en/release-notes/whats-coming
