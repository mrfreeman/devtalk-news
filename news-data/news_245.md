Cube's December 29 release notes for version 1.8.49 list support for Apache Iceberg reads and writes in Cube Store. The linked implementation notes mark the feature as a preview. Cube Store can query Iceberg tables registered in REST and AWS Glue catalogs, among others, and can join them with its own tables. The release also adds write operations ranging from appends to updates and merges.

For a team that already shares Iceberg tables across query engines, a useful first test is to create a scratch table in the same kind of catalog used in production. Read it through Cube Store, append a small batch, then open a fresh query in the team's other engine and check that it sees the new rows exactly once. That gives the team a concrete check on both read access and whether another engine sees the committed change.

Pay attention to rollback before trying writes. The implementation notes say older Cube Store versions cannot read the new metastore entries. They also warn that an older version with orphan file cleanup enabled may delete files under the Iceberg storage directory. Keep the first write test on storage that is separate from the production deployment.

https://github.com/cube-js/cube/releases/tag/v1.8.49
