Tencent tagged LoopForge 0.4.7 on January 2. The deployment guide for the self-hosted coding agent platform describes a change for runs assigned to a compatible Runner. Starting with Runner 0.13.9, the execution machine can keep the compressed workspace archive on its own disk. LoopForge keeps a record of the archive and its machine in MySQL. The guide calls for upgrading the platform API and workers before deploying these Runner builds.

The archive lives under the Runner's original workspace root. Changing the workspace path for new runs leaves earlier checkpoints at that location. The platform restores an archive through the original Runner, and registering a replacement with the same display name gives it a different identity. Tencent's guide calls for backing up the checkpoint directory, Runner identity and workspace bindings together with MySQL while writes are paused.

For a team that periodically replaces build hosts, a useful upgrade check is to save a workspace with a harmless uncommitted file, then restore it from a coordinated backup in a test deployment. Confirm that the file comes back before treating the host as disposable. A database restore alone can recover the checkpoint record while leaving the archive itself unavailable.

https://github.com/Tencent/LoopForge/blob/v0.4.7/docs/deployment.md
