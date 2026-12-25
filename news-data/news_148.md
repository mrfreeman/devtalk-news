Fallow released version 4.0.0 of its JavaScript and TypeScript code analyzer on December 24. The project's GitHub release notes describe two changes that can affect the same CI job. The JSON report puts findings into lists for each analysis when the full scan runs, and complexity findings now warn by default. A job that used to block a pull request on complexity can pass after the upgrade unless the team configures those rules as errors.

Checks for circular dependencies also need attention. In version 4, the dead-code command leaves architecture findings out of its report. A CI script that reads the old circular dependency count can silently let changes pass if its parser treats a missing count as zero. Use the architecture command or read the architecture section of the full report.

Before switching a required CI check, preview the changes with fallow migrate v4 and review the steps it prints. Run versions 3 and 4 against the same test branch with a known import cycle and a function that exceeds the team's complexity limit. Check the exit code and the parsed report in both runs. That makes it possible to spot a missing check even when the new job is green.

https://github.com/fallow-rs/fallow/releases/tag/v4.0.0
