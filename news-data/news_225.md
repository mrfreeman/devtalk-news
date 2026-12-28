Pistachio released version 1.99.0 on December 28. The project's GitHub release notes list a new drop-invalid-index flag for the plan and apply commands. PostgreSQL can leave an invalid index behind after a failed concurrent build. Earlier versions of Pistachio warned about such an index even when its definition matched the desired schema, leaving the repair to the operator.

With the flag enabled, Pistachio can plan a drop and recreate an invalid index that the desired schema still declares. If the schema omits it, the plan can contain just the drop. The flag is off by default, excludes partitioned indexes and their attached indexes, and is unavailable for the Aurora DSQL engine.

Before using it after a failed deployment, check PostgreSQL's index build progress view for activity on the affected table. A build in progress can also appear invalid in the catalog. Review the generated plan and confirm which indexes it will recreate before running apply.

https://github.com/winebarrel/pistachio/releases/tag/v1.99.0
