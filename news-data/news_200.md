Andrei Lepikhov published pg_track_optimizer 0.9.3 on the PostgreSQL Extension Network on December 27. The extension compares the row counts estimated by PostgreSQL's planner with the counts observed at execution. It supports PostgreSQL 17 and later. PGXN lists 0.9.3 as a testing release and 0.9.2 as the latest stable version.

Version 0.9.3 adds an opt-in setting that leaves temporary table names out of the query fingerprint. Otherwise identical statements can then share one statistics entry even when each session gives its temporary table a different name. The setting is off by default. It can also combine statistics for unrelated temporary tables if their shape and the queries against them are the same.

For a batch importer that creates a fresh staging table on every run, try the setting in a test database and compare how many times the grouped query ran. Grouping can make an estimate problem visible across runs that previously appeared as separate one-off entries. If several import jobs use the same table layout and SQL, keep per-job timing in the application so the combined database entry can still be interpreted.

The release also moves the extension's SQL objects into the fixed pgto schema. Existing dashboards may need to qualify those references and have access granted again, since access to query text and statistics defaults to superusers in 0.9.3. The new release starts with fresh statistics.

https://pgxn.org/dist/pg_track_optimizer/0.9.3/
