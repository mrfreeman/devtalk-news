Dagger released its stable 1.0.0 engine and CLI on December 21, according to the project's GitHub release notes. The tool runs containerized build and test functions locally and on CI runners. The migration guide says that 1.0 can load many existing 0.x projects, with exceptions for some configurations and API calls.

The full migration moves the workspace settings from dagger.json into dagger.toml and gives each module its own dagger-module.toml. Review the migration preview before applying it, especially if module code already lives under .dagger. Then check the instructions for that module's SDK before regenerating its bindings with dagger generate. Some calls removed in 1.0 still need changes even when a module keeps its 0.21 API target.

Try the upgrade on a branch with a CI job that actually crosses a module boundary. For example, run a test function that calls a separate module to start its test database. Run the same function locally and on a clean CI runner with 1.0.0 pinned, using the migrated manifests and checked-in generated files. Compare the test output and any artifacts consumed by later jobs. A clean runner helps surface missing generated files or dependencies that were present only on a developer's machine.

https://github.com/dagger/dagger/releases/tag/v1.0.0
