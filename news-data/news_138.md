Google identified an Ubuntu node issue in its December 23 Google Kubernetes Engine release notes. The GKE known issues page lists standby capacity buffers as affected from build 1.38.0-gke.6567002 onward. When a standby node resumes, its clock can drift, the node can become unreachable, or workloads can fail to start on it.

Standby buffers keep pre-provisioned nodes suspended until a workload needs capacity. An active buffer keeps its spare nodes running. Google lists three workarounds while a fix is pending. Teams can use active buffers, use Container-Optimized OS nodes, or stay on the 1.37 branch at build 1.37.1-gke.3020000 or later.

Before promoting an affected upgrade, inventory the node images and buffer strategies used by workloads that rely on fast scale-up. In staging, trigger a short burst that consumes spare capacity and time how long new Pods take to become Ready. Check which nodes took those Pods and whether they stayed healthy. If an active buffer is the temporary choice, measure the idle node cost alongside startup time so the team can size the buffer for the bursts it actually sees.

https://docs.cloud.google.com/kubernetes-engine/docs/troubleshooting/known-issues
