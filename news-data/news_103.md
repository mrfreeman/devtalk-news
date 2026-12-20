Kubernetes 1.38 promotes configurable file-owner UIDs for ConfigMap, Secret, downwardAPI and projected volumes to beta. The AtomicWriteVolumeUserFields feature gate is enabled by default in this release, so clusters can assign ownership when these files are created instead of fixing it later from a privileged container.

The change addresses a long-standing mismatch between application requirements and hardened Pod policy. Kubernetes has traditionally materialized files from these volume sources as root-owned. Some applications refuse to use sensitive files unless the expected operating-system user owns them. MongoDB replica-set key files and SSH host keys are examples cited by the Kubernetes project.

A common workaround is an init container that copies or changes ownership of the files before the application starts. That adds another container, extra scripting and a second place to reason about permissions. It can also be impossible under the restricted Pod Security Standard, where every regular, init and sidecar container must run as non-root and drop capabilities that would be needed for chown.

Kubernetes 1.38 adds two fields. defaultUser is configured on the volume source and sets the owner UID for all data files created from it. An item-level user value sets the UID for one selected file and takes precedence over defaultUser. This lets a Pod give most files to one runtime user while assigning a specific file to another UID when an image contains multiple processes.

The fields change user ownership, not the entire permission model. File modes still come from defaultMode or item-level mode settings, and group ownership continues to be managed through the Pod security context and fsGroup. A deployment therefore needs to evaluate owner UID, group ID and read or write bits together. Setting the right UID does not automatically make an overly broad mode safe.

For an application that runs with runAsUser 1000, a Secret volume can now declare defaultUser 1000 and mount the generated files directly. The Pod no longer needs a root init container merely to make the Secret readable by its main process. That reduces startup steps and makes the manifest compatible with a stricter admission policy.

The item-level override is useful when one volume contains several entries. A ConfigMap can use defaultUser 1000 for normal configuration while one item declares user 1001 for a helper process. The ownership is explicit in the workload specification instead of hidden inside a shell command that runs before startup.

This is especially valuable for platform teams that have been granting exceptions to restricted Pod security only because of volume ownership. The new API creates an opportunity to remove those exceptions. It does not justify deleting the old init container immediately from every workload. Images may depend on copy behavior, writable destinations or permission changes that the new UID field does not reproduce.

Migration should begin by identifying Pods that run chown against ConfigMap, Secret, downwardAPI or projected data. For each workload, record the container's runAsUser value, supplemental groups, fsGroup, mount path and expected file modes. Then replace only the ownership step in a test environment and confirm the application can start, reload configuration and rotate credentials.

Cluster version skew also matters. The feature is beta and enabled by default in Kubernetes 1.38, but a production cluster may still contain older control-plane or worker components during an upgrade. Teams should confirm that manifests using the new fields are accepted and scheduled only where the supporting components are present. Admission policies and manifest validators may also need updated schemas before they allow the fields.

A useful negative test runs the Pod under the restricted Pod Security Standard with all containers non-root and capabilities dropped. The workload should start without an ownership helper. Another test should set a deliberately wrong UID and verify that the application fails in an understandable way, so monitoring can distinguish a permission regression from an unrelated crash.

Secret handling still needs care. Correct ownership does not reduce who can read the Secret through the Kubernetes API, and it does not replace namespace boundaries, RBAC, encryption at rest or external secret-management controls. The feature narrows a filesystem-permission problem inside the Pod. It is not a new secret-distribution security boundary.

Teams should also check how their policy engine treats numeric identities. A fixed UID in a shared manifest may work with one image and conflict with another image built around a different user. If workloads are deployed across several environments, keep the UID aligned with the image contract and validate it in CI rather than assuming that 1000 is universally correct.

The Kubernetes project published the beta announcement on December 18, two days after the Kubernetes 1.38.0 release. Its documentation includes examples for volume-wide defaults and per-item overrides. The practical gain is small but important: ownership becomes declarative at the point where Kubernetes creates the file, allowing non-root workloads to meet strict application requirements without temporarily introducing root into the Pod.

https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/
