ClickHouse 26.12 introduces an experimental multiway merge join for inner joins on a common sorting key. The ClickHouse release presentation shows how the planner can combine several ordered inputs in a single merge, removing intermediate joins between pairs of tables. The 26.12 series shipped on December 19, and GitHub lists stable build 26.12.4.14 from December 22.

To try the optimization, set query_plan_join_multiway_merge to 1 for an individual query. Check EXPLAIN for MultiwayMergeJoin and verify how many inputs it covers. The planner needs ordered inputs. The release example joins the tables on their existing sorting key, and the feature is limited to inner joins.

In the ClickHouse team's example with 48 tables of 10 million rows each, version 26.12 took 1.4 seconds and used 3.6 GB before enabling the option. With the multiway merge, that example ran in 0.42 seconds and used 1.7 GB. Comparing the two plans on the same release isolates the effect of the option from other changes in 26.12.

A useful test would be a reporting job that joins several daily summaries by an account key. Run it twice on the same data snapshot with the setting off and on. Compare result counts and aggregates before comparing elapsed time and peak memory. Include a run with uneven key frequencies if that is typical of your data. A handful of accounts with many matching rows can still dominate the cost of the query.

https://presentations.clickhouse.com/2026-release-26.12/
