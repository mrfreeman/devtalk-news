The rqlite project released 10.11.1 on December 27. Its GitHub release notes say the distributed SQLite database raises the default threshold for automatically consolidating Raft snapshots from four to eight. Each consolidation leaves a single full snapshot. The patch also adds timing information for that operation to the Monitoring tab.

The higher threshold lets the database defer consolidation work and can leave more write-ahead log data on disk between runs. In a local test described by the maintainer, using a 513 MiB database and 4 MiB logs, the change cut total consolidation time from 5.68 to 4.34 seconds. The average individual run grew from 406 to 723 milliseconds.

For a write-heavy cluster, compare peak disk use and the slowest writes around consolidation before and after the upgrade. A test that ends before a consolidation runs can miss the longer pause, even if average write latency looks better.

The release also fixes an incremental snapshot issue and a permissions bug that could affect query results. The maintainers recommend upgrading deployments that use rqlite permissions. Prebuilt packages for Linux on x86-64 and Arm64 are available on GitHub.

https://github.com/rqlite/rqlite/releases/tag/v10.11.1
