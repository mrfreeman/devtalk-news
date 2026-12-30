The Beads project released 1.5.0 on December 30, the first stable version in its 1.5 series. The GitHub release notes say the task tracker now requires version 75 of its Dolt store schema. The migration recalculates blocked-task flags that an earlier migration could set incorrectly on older Dolt engines, leaving some ready work hidden. An operator must approve the migration with bd migrate schema. Running a 1.4 binary against the migrated database will fail, and going back requires restoring a backup.

For a database shared through a Dolt remote, the project calls for one designated clone to migrate the store and push the update. Other clones receive the migration by pulling. Teams using the Gas City orchestrator should install Gas City 1.6.0, also released December 30, before moving Beads to 1.5.0. Gas City reports which stores need migration and leaves that step to the operator.

For a shared agent backlog, rehearse on a copy with at least one open task whose blocker is closed and another whose blocker is still open. After the migration, check that the first task appears in the ready queue and the second stays blocked. Include CI runners and long-lived agent shells in the version inventory, since either can keep calling an older binary after developers have updated their own terminals.

https://github.com/gastownhall/beads/releases/tag/v1.5.0
