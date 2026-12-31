MiniMax released version 0.9.4 of its coding CLI on December 30. The changes merged for the release open third-party plugin catalogs to public builds. Teams can add a catalog from a Git repository or a local directory, manage it from the terminal interface or CLI, and let the tool refresh it in the background. A new status-line item can also show the open GitHub pull request or GitLab merge request for the current branch.

The MiniMax Code GitHub release notes list a downloadable npm archive for Node.js 22.19 or later on the 22 line, 24.2 or later on the 24 line, and the 25 and 26 lines. MiniMax reports installation and offline CLI tests on Linux and macOS. Those checks did not cover Windows or the live service. The archive uses the same package name and user data as the registry build, and the built-in updater still checks npm.

A team piloting a shared catalog can start with one reviewed plugin in a local directory and an isolated user profile. Check the installed CLI version and confirm the plugin works there, then repeat with the Git catalog. That gives the team a baseline for distinguishing a catalog refresh problem from a change in the CLI package or local configuration.

https://github.com/MiniMax-AI/minimax-code/releases/tag/v0.9.4
