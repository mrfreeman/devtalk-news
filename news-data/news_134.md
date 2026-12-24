AWS announced five new Aurora PostgreSQL engine versions on December 23. The newest is 18.7, alongside 17.12, 16.16, 15.20 and 14.25. The AWS What's New announcement says the builds include upstream PostgreSQL fixes and Aurora-specific changes. Each update stays within its existing major branch, so teams running 16 can pick up fixes without moving to 17 or 18.

Check the upgrade targets for the cluster's current version and AWS Region before planning a maintenance window. Aurora's user guide says automatic minor upgrades use the default minor version, so a newly available version may have a different schedule. In AWS Organizations, teams can use an existing rollout policy to order eligible clusters across three phases. The policy uses cluster tags for environment-specific ordering, and upgrades still run in each cluster's maintenance window.

A useful first phase is a cluster that runs the same connection pool and a sample of production queries. During the upgrade, track reconnect time and failed transactions as well as overall availability. After it, compare tail latency and execution plans for the queries that dominate database load. Those measurements give the team concrete criteria for deciding whether the next phase needs more investigation.

https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-postgresql-18-7-17-12-16-16-15-20-14-25/
