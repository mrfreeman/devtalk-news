The Qwen team released Qwen Code 0.32.0 on December 26. The GitHub release notes list a new Helm chart setting, harness.drainTimeoutSeconds, for deployments that run the hosted Harness on Kubernetes. A stopping Harness stops taking new sessions and uses the drain window to finish or hand off existing work.

The chart leaves the default at 45 seconds. It gives the pod a Kubernetes termination grace period 15 seconds longer than the drain limit. For example, a 90-second drain setting renders a 105-second pod grace period. A reply still streaming when the drain limit expires can be interrupted. The chart documentation also notes that a node drain or autoscaler can impose a shorter deadline.

Before increasing the timeout in production, run a rolling update in staging while a long reply is streaming. Check whether the session resumes on a replacement pod and how long the old pod holds its memory. A longer drain gives that reply more time to finish, but it can also leave more pods running during a rollout.

https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0
