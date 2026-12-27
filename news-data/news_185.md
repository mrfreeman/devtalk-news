Postgres.js released version 4.4.0 on GitHub on December 26. The release notes say a single cancel call on a transaction or reserved connection now targets all unfinished queries on that handle. The client treats each query as individually canceled, including pending work and cursors between batches. Queries submitted after the call are outside its scope.

The distinction matters when a web request starts several database reads to assemble one response. If those reads share a connection reserved for that request, a timeout handler can cancel them together without keeping a list of individual queries. If independent jobs share the handle, use per-query cancellation for a job that times out so the other jobs can still finish.

To check the timeout path, start several reads on a reserved connection, cancel while one is still running, and verify that the pending promises settle and a fresh query can run. Test transactions separately. Canceling a statement that is already running can leave the transaction aborted, so verify that the calling code handles rollback before retrying.

https://github.com/porsager/postgres/releases/tag/v4.4.0
