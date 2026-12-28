SQLSpec released version 0.78.0 on December 28. The project's GitHub changelog says both the synchronous and asynchronous migration verifiers now leave the database untouched when they find legacy checksums or an older tracking table. Previous versions could try to rewrite legacy checksums during verification. That could turn a startup or CI check into a permission error when it used a read-only database role.

The release leaves checksum updates to operations that already write migration state, including upgrade, downgrade and fix. It also makes upgrade planning and verification use the same database dialect when checking a squashed migration that keeps the original version number. This lets both commands interpret dialect-specific SQL consistently when deciding whether that migration is already recorded.

A useful regression test is to restore a staging snapshot that still has old migration metadata and run verification with the same read-only credentials used by the deployment check. Assert that the report is returned and that the tracking rows are unchanged. A brand-new test database may never exercise the legacy checksum path.

https://github.com/litestar-org/sqlspec/releases/tag/v0.78.0
