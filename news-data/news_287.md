Microsoft released Azure Functions CLI 5.0.0-rc.3 on December 28 under the azfunc command. Microsoft's release announcement says that developers can install the prerelease alongside Azure Functions Core Tools v4 and keep using the existing func command. The new CLI is a release candidate, so commands and output can still change.

The local Functions host, language workers and extension bundles are versioned separately from the CLI. A profile describes the versions that fit a particular hosting plan. For example, a team deploying to Flex Consumption can select the flex profile when it starts the app locally. That makes it possible to catch dependencies on a host or bundle version that the target plan has yet to receive.

A useful migration test is to add a separate CI job for the release candidate on one existing app. Check project creation and local startup independently. The release reorganizes project scaffolding under azfunc new app, so a script that creates projects needs more than an executable rename. Run the same trigger tests in both jobs and record the selected host and bundle versions so differences are easier to trace.

https://techcommunity.microsoft.com/blog/appsonazureblog/the-azure-functions-cli-release-candidate-is-here-help-us-validate-it/4584632
