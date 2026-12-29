Databricks released CLI 1.34.0 on December 29. The project's GitHub release notes describe a recovery change for the direct deployment engine in Declarative Automation Bundles. It saves progress before steps that may take time or fail. If the CLI exits partway through a tracked create or update, a later deploy can finish the interrupted work.

The retry also checks resources that the platform is still bringing up. It waits for a pending resource before resolving references to it. If the resource has reached a failed state, the deploy reports the failure and its dependents cannot proceed.

A useful CI check is to cancel a staging deploy after an asynchronous resource starts provisioning, then deploy the same bundle to the same target. Check that the retry tracks the original resource and that dependent resources proceed only after it becomes ready. That tests the case a normal deploy misses, where the CI process has ended but the platform is still working.

https://github.com/databricks/cli/releases/tag/v1.34.0
