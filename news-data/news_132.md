OpenAI released Codex CLI 0.180.0 on December 23. The GitHub release notes list a new --effort flag for codex exec and codex review. That lets a script choose how much reasoning to request for each invocation. Local runs also gain flags for output verbosity and reasoning summaries, so teams can configure those separately from reasoning effort.

For local and remote execution, the explicit effort flag takes precedence over an effort value supplied through the generic configuration override. For Cloud execution, the CLI carries the flag into the new Cloud turn and rejects unsupported levels before sending the request. Teams migrating scripts that use both execution paths should check the settings against each path before rolling out a shared wrapper.

A practical use is to keep routine documentation checks at a modest effort and give a separate review job more room to examine changes that cross service boundaries. Before changing the default in CI, run both settings against the same set of diffs with the model and prompt held fixed. Compare elapsed time, token use where available, and which findings reviewers can reproduce. That gives the team a basis for deciding which jobs benefit from the extra reasoning.

https://github.com/openai/codex/releases/tag/rust-v0.180.0
