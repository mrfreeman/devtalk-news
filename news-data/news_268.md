Alibaba released Open Code Review 1.15.6 on December 30. The release notes on GitHub describe a change to the file summaries used by the automated review agent. When Git reports a rename, the summary now includes the original and new paths. It also includes old and new file modes when those change. Version 1.15.6 is available on npm.

The linked pull request explains that the agent uses this information when planning the review, grouping related changes and reviewing individual files. A script that loses its executable bit can now show up as a mode change even when its line counts are zero. The same summary can describe a move and a permission change together.

An upgrade check can use a small branch that moves a script invoked directly by CI and removes its executable bit. Leave the workflow file as it was. The new summary should identify the old path, the new path and the mode change. Use the summary to check whether the review catches the stale path and the lost executable bit as two separate reasons the CI step could fail.

https://github.com/alibaba/open-code-review/releases/tag/v1.15.6
