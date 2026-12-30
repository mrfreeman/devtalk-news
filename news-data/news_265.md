Kestra released version 2.1.3 on December 29. Its changelog lists a fix for installations that use PostgreSQL as the queue backend. The old 32-bit sequence could issue offsets up to 2,147,483,647. Once it reached that ceiling, PostgreSQL could no longer assign new offsets. The patch widens both the sequence and the column that stores each offset to bigint.

The age and throughput of an installation matter when deciding how soon to upgrade. A queue can have few live rows even after its sequence has issued billions of offsets. Check the sequence position directly to gauge how much room is left. Kestra's migration skips the type change if the column is already bigint.

For an installation that still uses 32-bit offsets, rehearse the upgrade on a recent database copy. PostgreSQL can lock and rewrite a table when a column changes type, so time the migration on a queue table close to production size. Then run a small workflow and verify that the queue accepts and processes new work. That gives the team a basis for choosing a maintenance window.

https://kestra.io/docs/changelog/v2.1.3
