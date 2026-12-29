Kilo's GitHub release notes for the December 28 JetBrains plugin update describe a new way to review work done by an agent in Kilo Cloud. Version 7.2.1 puts hosted sessions in Agent Manager alongside local worktrees. A developer can see how saved changes compare with the base branch, inspect edits still in the cloud workspace, or open the diff for a published pull request. The plugin also shows linked pull request status when available.

Creating a cloud workspace from the IDE requires a Kilo sign-in and a project with a Git remote. The workspace runs on Kilo Cloud and its session can appear in the IDE without a local checkout of that workspace. Kilo's JetBrains documentation says cloud session prompts currently accept text only, with no file attachments or file mentions.

For a team trying this on a small refactor, start by checking the workspace diff for edits the agent has yet to commit. Once there is a pull request, use the published diff to verify that those intended changes made it into the revision under review. Keeping those two checks distinct helps catch a patch that looked complete in the workspace but was only partly committed.

https://github.com/Kilo-Org/kilocode/releases/tag/jetbrains/v7.2.1
