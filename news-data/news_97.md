Oracle highlighted MySQL 27.1.0 Early Access on December 19, eight days after the preview build was dated December 11. The build is available through MySQL Labs for preview, assessment and feedback. It is not a production release.

The two most consequential changes target replication and large transaction commits. New asynchronous replication channels using the Change Stream Applier can keep relay-log traffic in memory, while Binlog Optimization for Large Transactions can avoid copying an eligible spilled transaction cache while the binary-log lock is held.

The in-memory relay log is limited to Change Stream Applier channels configured with applier version 2. It passes encoded events through a queue for each channel instead of writing and reading ordinary disk relay logs. New channels using this applier enable the feature by default. Existing channels upgraded from an earlier version keep their disk relay logs unless an operator changes the configuration.

That boundary is important for testing. A team that installs the preview and sees no reduction in relay-log disk activity may still be using the classic applier or an upgraded channel with the previous setting preserved. The first verification step is to identify the applier version and effective channel options rather than assume the new path is active.

The default in-memory limit is 128 MiB per channel, and the default spill threshold is 16 MiB. Transactions above the spill threshold use temporary files next to the relay logs. The configured memory limit covers declared transaction payload bytes, not decoding overhead or the complete server process footprint, so it should not be treated as a hard upper bound for memory planning.

Recovery behavior changes the operational tradeoff. A full replica stop, server restart or crash discards received but uncommitted transactions from the in-memory queue. Recovery fetches them again from the source using durable executed GTIDs. The source must retain those transactions until the replica commits them. If they have already been purged, disabling the feature will not reconstruct the lost queue and the replica may need to be reprovisioned.

This makes retention and failure testing part of the adoption decision. Before enabling the feature on an important replica, operators should simulate a restart during a large transaction, confirm the replica resumes through GTID auto-positioning and verify that the source's binary-log retention window comfortably covers the longest expected lag and maintenance interval.

BOLT addresses a different bottleneck. When a large transaction spills its binary-log cache to disk, the normal commit path can copy that cache while holding the binary-log lock. For an eligible transaction, BOLT promotes the existing spill file into the binary-log sequence instead. Oracle says this can reduce contention between a large commit and concurrent smaller commits.

The optimization is enabled by default in the preview with a threshold of 128 MiB. The threshold can be lowered to 10 MiB, but it is kept at least as large as the binary-log cache size. Status counters expose successful promotions and above-threshold transactions that still used the standard path.

Not every large transaction qualifies. Promotion requires row-format logging, disabled binary-log encryption, disabled transaction compression and no statement-format events or changes to nontransactional tables. An ineligible transaction falls back to the standard path without returning an error to the client. A benchmark that counts only transaction size can therefore miss the reason BOLT did not activate.

The temporary files also move capacity pressure to the binary-log volume rather than the general temporary directory. Concurrent large transactions can consume substantial space before commit. Teams should monitor that filesystem, test cleanup after a crash and verify alerts against the new status counters before comparing latency.

There are failure modes worth rehearsing. A spill-file synchronization failure early in commit can roll the transaction back. A fatal failure after BOLT starts rotating the binary log can abort the server to avoid inconsistency. The safer experiment is a disposable replica or isolated staging cluster with realistic transaction sizes, not a first trial on the only writer.

MySQL 27.1 also adds a dedicated optimizer plan for eligible unfiltered COUNT queries. The Hypergraph optimizer can select a Count rows operation instead of using a more general plan. Engineers should confirm the chosen plan with EXPLAIN ANALYZE and measure their own table and storage-engine behavior rather than assume every COUNT expression benefits.

MySQL REST Service gains Performance Schema instrumentation for HTTP requests. Once enabled, operators can inspect timings and status codes from SQL. This can make database-side REST latency visible alongside other server events, but it does not replace end-to-end tracing through gateways, clients and network hops.

A practical evaluation can separate the features into three experiments. First, compare replica disk writes, lag and memory on otherwise identical Change Stream Applier channels with the in-memory relay log enabled and disabled. Second, run concurrent commits above and below the BOLT threshold and confirm the promotion counters. Third, inspect COUNT plans and REST instrumentation without changing the replication configuration.

Each experiment needs failure tests as well as a throughput graph. Restart the replica while transactions are queued, let a transaction spill, constrain the relevant filesystem and verify how monitoring reports a fallback. Record the source retention needed for recovery and the extra memory beyond the configured queue payload.

The preview also contains replication fixes, including commit-order and channel cleanup cases. That makes performance comparisons against an older build useful, but it also means a result can reflect multiple changes. Pin the exact 27.1.0 Early Access build, keep the production version unchanged and document every nondefault option.

Oracle's MySQL blog is the primary announcement for the December 19 feature summary and download path. The detailed MySQL release notes provide the limits, defaults and recovery rules. The engineering opportunity is lower relay-log disk I/O and less binary-log lock contention. The main risk is enabling those paths without understanding when they spill, fall back or require the source to replay data.

https://blogs.oracle.com/mysql/a-first-look-at-mysql-27-1
