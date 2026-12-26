DokaDev released Datarig 0.64.1 on December 26. The terminal database client now warns when a connection drops during a statement that may write and the client cannot determine whether it committed. In a run of several statements, it identifies the one that was underway. The GitHub release notes describe the change for PostgreSQL, MySQL, MariaDB and SQL Server connections.

A dropped connection can leave the client without the result even when the database has applied the change. Consider a one-off import that inserts new rows with generated IDs. Running the same import again can make a second copy of the data. A stable import ID with a uniqueness constraint, recorded in the same transaction as the import, gives the operator a way to check the outcome after reconnecting and guard against duplicate imports.

The release includes archives for Linux and macOS on Arm64 and x86-64, plus an x86-64 Windows build. The maintainer says the Windows build has run through CI and has yet to be used on Windows outside it.

https://github.com/DokaDev/datarig/releases/tag/v0.64.1
