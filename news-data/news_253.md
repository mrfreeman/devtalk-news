The gVisor GitHub release notes for build 20261229.0, published on December 29, list a fix for named cgroup v1 hierarchies without a resource controller. In that setup, a child process could lose its parent's cgroup membership. The previous behavior could also leave a filesystem reference behind and make later cgroup moves fail. The update tracks membership by hierarchy and enrolls tasks in active named groups.

This matters for workloads that use named v1 hierarchies to organize processes inside a sandbox. A service can start normally while a worker it launches ends up outside the group that its supervisor expects. For a staging rollout, run the usual service and worker startup under runsc and check that the supervisor sees both in the intended hierarchy. A startup health check alone only confirms that the service came up.

The release notes point to the project's APT repository and release bucket for binaries.

https://github.com/gvisor/gvisor/releases/tag/release-20261229.0
