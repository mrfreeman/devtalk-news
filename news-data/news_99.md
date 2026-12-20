AWS documented two Aurora DSQL changes on December 17 and announced them publicly on December 18: PostgreSQL triggers and a three-active multi-Region topology. Together they remove two practical gaps for teams evaluating the distributed SQL service, but neither feature is a drop-in reason to move an existing workload without tests.

Aurora DSQL triggers can run before or after INSERT, UPDATE or DELETE, once per row or once per statement. The service also supports INSTEAD OF triggers on views, WHEN conditions, UPDATE OF column lists, transition tables and constraint triggers that can be deferred until the end of a transaction.

Trigger functions must be written in PL/pgSQL. C trigger functions are not supported. DDL event triggers are also unavailable, and Aurora DSQL does not support TRUNCATE, so applications that depend on ON TRUNCATE triggers must redesign that path around DELETE or another explicit operation.

The feature matters most for applications that keep audit rows, derived values or validation rules inside PostgreSQL. Moving that logic into a trigger can avoid an additional application round trip and keep writes to related tables in the same transaction. It can also reduce the amount of database-specific logic that must be removed during an Aurora DSQL migration.

Compatibility still has an important ordering difference to test. Aurora DSQL checks primary key and unique constraints at the end of a statement, and checks foreign keys after AFTER triggers have run unless the constraint is deferred. A row-level AFTER trigger can therefore execute for a row that a later constraint check rejects.

The failed statement writes nothing, but observable effects still matter. A trigger can raise its own error before the database reaches the expected unique or foreign-key violation. Notices already sent to the client remain visible, and sequence values consumed by nextval remain consumed even when the statement fails.

Application code that currently handles SQLSTATE 23505 or 23503 should not assume those are the only errors around a constrained write after migration. Trigger functions need tests for invalid references, duplicate keys and their own raised exceptions. Monitoring should also distinguish the outer statement failure from an error produced inside the trigger.

The second change adds a topology with three peer Regions and no witness Region. Each Region receives a full copy of the data, exposes its own endpoint and serves reads and writes against one strongly consistent logical database.

The previous multi-Region design remains available. It uses two active peer Regions plus a witness Region. The witness stores encrypted transaction logs, does not store encryption keys, has no managed endpoint and does not expose data to users.

Three active endpoints can simplify an application that already serves traffic from three supported Regions. Instead of routing one Region to a remote peer or treating the third location only as quorum infrastructure, each application deployment can use a local Aurora DSQL endpoint for both reads and writes.

The topology is selected when the cluster is created and stays fixed for the cluster's lifetime. This is not a switch that can be enabled on an existing two-peer cluster. A team that wants three active Regions should plan a separate cluster and an explicit data migration or cutover.

That fixed choice also changes disaster-recovery exercises. With three peers, there is no witnessRegion value in the cluster description. Automation, inventory checks and infrastructure policies that assume every multi-Region cluster has a witness must handle both shapes.

The two features should be evaluated separately. A single-Region staging cluster is enough to test trigger syntax, error ordering and transactional behavior. The three-Region topology needs latency, failure and routing tests from every application Region, including what happens when one endpoint or Region is unavailable.

A practical trigger migration begins by listing definitions from the source database, classifying row, statement, view and constraint triggers, and identifying unsupported C, event or TRUNCATE cases. Then replay successful and rejected writes and compare SQLSTATE values, notices, sequence gaps and audit-table contents.

For the topology test, provision a new three-peer cluster in the intended supported Region set, deploy the same schema and direct each application instance to its Regional endpoint. Measure commit latency and retry behavior rather than only local read time, because strong consistency still coordinates distributed writes.

AWS says triggers are available in every Region where Aurora DSQL is offered at no additional feature charge. Three-active clusters are available wherever Aurora DSQL supports multi-Region clusters. Normal service usage, cross-Region architecture and observability costs still need to be modeled for the actual workload.

The Aurora DSQL release notes and user guide are the primary sources for both December changes. The useful engineering outcome is broader PostgreSQL compatibility plus a third active application location. The migration risk is assuming familiar trigger behavior or treating a permanent topology decision as a routine configuration change.

https://docs.aws.amazon.com/aurora-dsql/latest/userguide/release-notes.html
