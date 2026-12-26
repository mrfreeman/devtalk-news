Dify 1.21.1 was released on December 25. The project's GitHub release notes say its workflow engine, Graphon 0.10.0, now writes version 4 checkpoints when a run pauses. The upgraded engine can load older reply checkpoints. Workers on Dify 1.21.0 cannot read the new format, so a rolling deployment can strand a paused run if an old worker picks it up.

Dify's upgrade guide tells operators to drain old consumers for workflow execution and resume tasks, then start the upgraded resume workers before the API, Builder or trigger workers can write the new checkpoints. On rollback, keep upgraded resume workers in service until every run using the new format has finished. That includes runs that pause a second time.

For a staging rehearsal, use a workflow that stops twice for human input. Pause it on 1.21.0, resume it after the upgrade, and let it reach the second pause on 1.21.1. Then roll back the components that start runs while leaving the new resume workers up, and submit the second reply. Check that the run finishes with the expected output before reverting those workers. A health check or a newly started workflow alone would miss this version boundary.

https://github.com/langgenius/dify/releases/tag/1.21.1
