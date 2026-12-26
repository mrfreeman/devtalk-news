The Distrobox project published version 2.0.0 on December 25. Distrobox integrates Linux containers with the host so developers can use another distribution's tools from their usual workstation. According to the project's GitHub release notes, the new Go executable handles operations such as creating, entering and assembling containers. It can detect supported container engines, including Podman and Docker.

The release preserves the existing command names, configuration files and manifests. Containers created with version 1 can still be used. The new migrate command converts an existing container to the version 2 layout and can target one container at a time. Version 2.0.0 is a stable upstream release. Package availability depends on the distribution and repository, so check the installed version before using the migration command.

For a workstation with several toolchains, start by opening an existing container under version 2 and running the build script you already use. Check that the script can read the usual project directory and write its output where the host expects it. Then try the migration on one disposable container and repeat the same checks. This gives you a baseline for the executable upgrade and a separate test for the container layout change.

https://github.com/89luca89/distrobox/releases/tag/2.0.0
