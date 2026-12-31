Harper 3.5.0 fixes mixed output when its command-line grammar checker lints a directory. Automattic's December 29 release notes on GitHub list the fix. The CLI still checks files in parallel, but it now holds the standard output lock for the duration of each file's report. A diagnostic from a second file can no longer land in the middle of the first file's report within the same invocation.

For a documentation job that lints a whole repository, this makes the CI log easier to read. A reviewer can follow a warning through its surrounding context even when many files produce diagnostics at once. The lock keeps each block intact. The blocks themselves can still arrive in different orders because workers can finish at different times.

Teams that save lint reports as test fixtures can use this distinction when upgrading. Run the new CLI against a small directory with known warnings in several files, then check that each file's diagnostics stay together. If a test also needs stable ordering, compare reports by file path before checking the expected warnings. That keeps the test focused on the diagnostics even when worker timing changes.

The 3.5.0 source is available under the GitHub release tag. Teams that build the CLI from source can pin that tag in their CI setup.

https://github.com/Automattic/harper/releases/tag/v3.5.0
