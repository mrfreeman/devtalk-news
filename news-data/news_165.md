Redpanda Data released Connect 4.125.0 on December 25. Its GitHub release notes describe a change to the initial snapshot of Oracle tables with a snapshot filter. The connector used to rerun the filter for each page of primary keys. It now executes the configured query once in a read-only transaction and reads the rows through a single cursor. Chunked snapshots for unfiltered tables keep their existing behavior. The Oracle connector requires an enterprise license or a trial key.

The change matters when Oracle cannot use an index to return matching rows in primary-key order. The old approach could make the database scan and sort the same qualifying range for every page. The new path removes that repeated work, and the connector no longer guarantees primary-key order for filtered snapshots.

Before upgrading an ingestion pipeline, try a fresh snapshot of a representative partitioned table against a staging destination. Compare the sets of primary keys at a fixed point in time and record how long it takes to reach the live stream. If a downstream job builds batches or checkpoints from the order in which keys arrive, test that assumption separately. A row-count check alone can pass while an order-dependent consumer still produces the wrong result.

https://github.com/redpanda-data/connect/releases/tag/v4.125.0
