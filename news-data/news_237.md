ClickHouse published stable build 26.12.10.4 on December 28. The release includes a change to MergeTree text indexes that store token positions for phrase search. The database now rejects these index definitions if their effective posting list codec is set to none. The check applies whether the value comes from the index definition or from the table setting it inherits.

ClickHouse documentation says phrase queries can fail when they reach older parts whose index was written without a codec. Those indexes need to be rebuilt with a supported codec. The restriction applies to indexes configured to store positions for phrase search. Token-only indexes can still use the none setting.

For a log search service, start by inspecting the table definitions and their inherited settings. Run a representative hasPhrase query against a staging copy that includes old partitions as well as newly inserted data. A test that creates a fresh table can miss the on-disk format used by partitions already in production.

https://github.com/ClickHouse/ClickHouse/releases/tag/v26.12.10.4-stable
