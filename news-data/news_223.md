Kubernetes 1.35 entered maintenance mode on December 28. The Kubernetes 1.35 release page says the branch now accepts only critical security fixes and reaches end of life on February 28, 2027. The latest published patch on that page is 1.35.12, released on December 8.

For self-managed clusters, upstream policy requires the API server to move through each minor version in order. A cluster on 1.35 therefore goes through 1.36 even if the final target is newer. For a managed cluster, check the provider's support calendar and the versions offered in its release channel before scheduling the work.

During a staging upgrade, test a real workload rollout with the same admission webhooks and operators installed as in production. A healthy control plane can still leave deployments stuck if an admission webhook rejects new objects or an operator depends on an API that changed. Rehearsing the 1.36 step gives the team time to diagnose those failures before the 1.35 support window closes.

https://kubernetes.io/releases/1.35/
