WodenBase released version 1.2.1 on December 30. The project's GitHub release notes introduce compare-sql, a command in the migration client for teams evaluating a move from MySQL. It takes candidate queries from a SQL file, a slow query log or MySQL Performance Schema. The default preview selects statements for review. The client runs them against both servers only when the operator adds the --execute flag.

The comparison is limited to eligible read-only SELECT statements. It checks result metadata and rows as well as elapsed time. The two servers work from independent snapshots, so a change to the underlying data during a run can look like a compatibility problem. Use copies taken from the same data with writes paused on both during the comparison.

For an application with a monthly billing report, start with a short file of actual report queries and include cases with missing values and repeated rows. Compare the results before looking at timing. If a query returns a page sorted by date, include a unique tie breaker such as an invoice ID so both servers have the same ordering rule. A clean run gives evidence about those reads. Exercise inserts, updates and transaction behavior separately before switching production traffic.

https://github.com/yzsind/wodenbase/releases/tag/v1.2.1
