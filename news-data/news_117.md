OpenObserve released version 1.3.0 on December 23. The project's GitHub release notes list a graphical EXPLAIN ANALYZE view for distributed queries. In the Logs UI, the profile shows the operators that ran and how much time and data each one handled. The summary includes wall time, CPU time across nodes and bytes scanned. You can select one node to see its contribution to the plan.

The Analyze action runs the query. Start with a short, fixed time range when investigating a slow production search. For example, take a dashboard panel that joins errors from two log streams and gets slower around deploys. Compare scanned bytes and execution times across nodes. If most nodes scan a lot of data, try adding a narrower service or time filter. If one node takes much longer on similar input, check that node's resource metrics for the same interval. Both patterns can slow a panel by the same amount, but they call for different investigations.

When you change a filter, compare the result against the original before treating the faster run as a fix. For an incident dashboard, that means checking that the revised query still counts the failures the panel is supposed to surface. Keep the time range fixed for the comparison and record whether either run benefited from a warm cache.

The Logs UI requests the structured profile when you select Analyze. A plain EXPLAIN ANALYZE request still returns a text plan unless the caller opts in to the additional profile field. Self-hosted teams can take the 1.3.0 build from the project's releases and check the new view on a staging query before upgrading the cluster.

https://github.com/openobserve/openobserve/releases/tag/v1.3.0
