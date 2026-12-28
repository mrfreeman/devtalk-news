Alibaba's Qwen team released Qwen Code 0.33.1 on December 28. According to the project's GitHub release notes, Web Shell, the terminal CLI and the local daemon's session API now remember the last reasoning effort chosen for each model route. Switching models loads the destination route's preference. Turning thinking off preserves the previous effort level so it can be restored when thinking is enabled again.

The change affects future sessions in trusted local workspaces. A setting changed during one conversation can become the default for the next conversation on that route. Already active sessions keep their own selections. Standalone, managed, SSH and untrusted sessions keep their adjustments in memory without writing them to shared settings.

For developers comparing two models on the same coding task, record the reasoning setting alongside the model route when the run starts. Reusing the same prompt after switching models may pick up a different effort level from an earlier session. Fixing both settings makes it easier to tell whether a difference in response time or token use came from the model or from how it was configured.

https://github.com/QwenLM/qwen-code/releases/tag/v0.33.1
