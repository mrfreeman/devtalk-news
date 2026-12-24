The Pgpool Global Development Group released Pgpool-II 4.8.0 on December 22. Its release notes describe an optional mode for PostgreSQL clusters with streaming replication that takes writes from other sessions into account when deciding where to send a read. In earlier versions, the comparable adaptive mode tracked writes within the current transaction.

Set disable_load_balance_on_write to dml_adaptive_global to have Pgpool-II remember recently written tables in shared memory. Reads that touch those tables temporarily go to the primary. The window uses measured replica delay when time-based monitoring is configured. Without that monitoring, the documentation says it stays at the default minimum of 100 milliseconds. The tracking map also has a size limit and can evict an entry when it fills up.

Consider an order API that commits a status change and a second service that immediately reads the order over a different connection. In staging, introduce replica lag, run the two calls and record both the returned status and which database served the read. Repeat under a burst of writes to the same table and watch the primary's read traffic. Pgpool-II tracks the table, so writes to one order can also send reads of unrelated orders on that table to the primary.

Keep an explicit primary read where a workflow must see a committed change immediately even during a lag spike. The new mode uses a time window and a bounded map. It can reduce stale reads while keeping replica capacity available for other queries.

https://www.pgpool.net/docs/4.8/en/html/release-4-8-0.html
