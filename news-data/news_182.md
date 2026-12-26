Garry Tan's gstack project published version 1.115.0.0 on December 26. The GitHub release notes say the upgrade removes the bundled qa, qa-only and design-review skills from supported tools, including Claude Code and Codex. Custom skills with those names stay in place. Teams that call the bundled skills from repository instructions will need to update those instructions or provide their own skills.

The ship workflow also changes its default review step. For a change that can be rolled back, it runs tests and CI and records how to roll back in the pull request. The workflow asks for another model or a person to review changes marked as irreversible. Several old review commands and policy settings were retired, including the gstack-review-plan command and the review_scope setting.

A useful upgrade test is to take two pull requests through staging. For a visual change, ask the agent to check the affected page at desktop and mobile widths and record the results. For a migration that permanently removes data, check whether the ship workflow requests the second review. If your team requires independent review on both types of change, keep that requirement in the repository's merge rules so it applies even when the agent does not start a reviewer.

https://github.com/garrytan/gstack/releases/tag/v1.115.0.0
