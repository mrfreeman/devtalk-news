The gVisor project published release 20261231.0 on December 31. The GitHub release notes list a fix for the containerd shim that runs gVisor containers. Its version request could fail intermittently even when the runsc executable was present and returned its version.

The shim already has a process reaper that collects exit statuses from child processes. The previous version check used a separate wait for the runsc subprocess. If the reaper collected the exit status first, that second wait could report that there was no child process. The patch routes the version check through the same process monitor the shim uses for its other runsc calls. The maintainers observed the failure in ARM64 testing. The release page lists binaries through the gVisor package repository and release bucket.

For a rollout check, exercise the version request through the containerd integration on a canary node and repeat it several times. Then start a disposable container using the same runtime configuration. This checks both the diagnostic path and the workload path, which helps distinguish a version probe failure from a runtime that fails to launch containers.

https://github.com/gvisor/gvisor/releases/tag/release-20261231.0
