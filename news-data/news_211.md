The Addax project published 2026.12-alpha.2 on December 27, the second preview of its Go engine for batch data transfers. According to the project's GitHub release notes, each archive now includes a precompiled JDBC bridge. Jobs that use the bridge need a Java runtime and the database vendor's JDBC driver. The bridge itself runs on Java 8 or later and can be used without compiling it on the machine that runs the job.

The preview also fixes a mismatch between the columns requested by a JDBC job and the metadata returned by the bridge. This matters when an extraction selects only some fields or changes their order. The MongoDB reader and writer regain support for versions 4.0 and 4.2. The release remains an alpha for evaluating jobs that currently run on Java Addax 6.x.

To compare the engines, replay a small extraction against a test database and request columns in a different order from the table. Include values that make a column swap easy to spot, then check the output column order, data types and row count against the same job on Java Addax. Matching row counts alone can miss a column mapping error.

https://github.com/wgzhao/Addax/releases/tag/2026.12-alpha.2
