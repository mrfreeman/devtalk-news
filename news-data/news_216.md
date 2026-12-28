LynxDB published version 26.12.6.17 on December 26. The project’s GitHub release notes describe a new way to export log query results directly from the HTTP API. A client can request an Arrow IPC stream for a columnar analysis pipeline or a Parquet file for storage and later queries. JSON remains the default for paged results, and the streaming endpoint still defaults to NDJSON.

The query API also negotiates gzip or Zstandard over HTTP. Parquet uses internal Zstandard compression, and an Arrow stream configured to compress its IPC buffers skips the extra HTTP compression layer. The API documentation says that mixed-type values in Arrow are represented as JSON text. For sources without schema metadata, the first batch determines the columns unless the query selects fields explicitly.

For a log pipeline that currently parses newline-delimited JSON and converts it to a table, try returning Arrow from the same query. Select a fixed set of fields and compare row counts, timestamp types and nulls with the old pipeline before measuring throughput. For file exports, check the LynxDB error trailer through the same HTTP client and proxy you use in production. A stream can start successfully and still leave an incomplete file.

https://github.com/lynxbase/lynxdb/releases/tag/v26.12.6.17-stable
