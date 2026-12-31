ClickHouse published stable build 26.12.13.5 on December 31. The source tagged in the project's GitHub release includes two fixes for automatic parallel replicas, the optimizer that can decide to split query work across replicas. One fix prevents a planner for the whole query from being invoked inside the affected join and local-read subplans. The regression tests cover a join with deferred column reads and a subquery that already uses parallel replicas.

The second fix checks that corresponding MergeTree reads use matching filter conditions and other index-analysis inputs before copying analysis from a single-node plan into a candidate parallel plan. If those checks fail, the optimizer skips that rewrite. This matters because the candidate can have a different read shape even when both plans originate from the same SQL query.

For an upgrade test, run a representative dashboard query with joins and a selective date filter several times in staging. The first run can collect statistics that a later execution uses to choose the parallel plan. Check that the results agree with a single-node baseline, then use query logs to see when automatic parallel replicas were applied. A one-off timing on a fresh instance can miss the planning path that this patch changes.

https://github.com/ClickHouse/ClickHouse/releases/tag/v26.12.13.5-stable
