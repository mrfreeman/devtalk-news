Redis completed its review of a development-system intrusion and said no Redis software, package, container image, client library or Terraform provider was modified or replaced. The final incident update was published on December 17 at 23:26 UTC. One operational change still affects engineers: the signing keys for the Redis Open Source APT and RPM repositories were replaced.

The incident began with access to a service used for test results on December 13. According to Redis, an attacker then used compromised credentials and GitHub tokens to add unauthorized workflows to public and internal repositories. Some workflows ran in internal projects and exposed a limited set of credentials through job output or files. Malicious workflows added to public Redis Search, RedisJSON and Redis Time Series repositories were held for approval by GitHub and did not run.

Redis disabled GitHub Actions across the affected repositories, isolated build and test systems and rotated credentials. By December 15, the incident inventory covered 208 repositories. The company also replaced three GitHub App keys used for releases and revoked other credentials that might have been exposed.

The release review is now complete. Redis says it found no unauthorized changes to Redis Open Source code or packages. The audit of Redis Software distribution storage showed reads of existing artifacts but no writes, deletions or permission changes. Docker Hub activity for the redis and redislabs organizations showed no attacker activity.

Redis Cloud production databases were not accessed and the service was not interrupted. The company did confirm that 8.4 MB of backup data was retrieved from 26 entry-level databases purchased through third-party services and stored in Redis-managed storage. Redis says the exposure did not extend to other tiers and that affected owners were contacted directly.

The Redis Cloud Terraform provider 2.21.0 also passed the completed review. Redis compared all 13 published platform archives with signed checksums and the Terraform Registry and OpenTofu Registry records, then rebuilt every binary from the tagged source. The rebuilds were byte-for-byte identical to the published files.

Official client libraries were not affected. Redis says no new Redis package was published to crates.io, PyPI, npm or Maven Central during the incident. Official container images were also reviewed without finding attacker activity. Based on these checks, Redis says users do not need to roll back, pin or reinstall versions solely because of this incident.

The exception is Linux package repository trust. Redis replaced the previous Open Source signing key, created separate APT and RPM keys and re-signed repository metadata and current RPM packages. The company tested installation on supported Debian, Ubuntu, Rocky Linux and Amazon Linux releases. Packages verify with the new keys and are rejected when only the old key is trusted.

Teams that install Redis Open Source from packages.redis.io must remove the old key and configure the replacement before their next install or update. This applies not only to a developer workstation. A pinned key can be embedded in a base image, cloud-init script, configuration-management role, Kubernetes build job or internal package mirror. Updating one interactive host while leaving automation unchanged creates a delayed failure during the next rebuild or security patch.

A practical check starts by locating every reference to the Redis repository key or fingerprint in infrastructure repositories and golden-image pipelines. Rebuild a representative Debian or RPM-based image from an empty package cache, confirm signature validation succeeds with the new key and confirm the old key is absent. The negative test matters because a machine that trusts both keys can make a successful installation look like a completed rotation.

Internal mirrors need a separate decision. If the mirror validates upstream metadata and signs an internal repository with the organization's own key, rotate the upstream Redis trust on the mirror and verify the import job. If workloads connect directly to packages.redis.io, each image or host needs the Redis replacement key. Teams should document which trust boundary they actually use instead of copying the same command into both layers.

There is no reason to disable signature verification as a workaround for a failing update. A signature error after this incident is useful evidence that a machine or pipeline still carries the old trust configuration. Bypassing the check would remove the control Redis strengthened and could allow an unrelated repository problem to pass unnoticed.

Redis has paused new releases while it restores build and release pipelines with new credentials. The replacement signing process keeps private keys in AWS Key Management Service rather than GitHub Actions. That reduces the chance that repository-level workflow execution can directly expose a package signing key, although the surrounding release permissions and approval process still require normal defense in depth.

For engineering organizations, the larger lesson is about CI secret boundaries. A workflow in a low-profile module or benchmarking repository should not automatically reach credentials that can sign or publish unrelated production artifacts. Environment approvals, minimal job permissions, protected tags, isolated signing services and short-lived publishing credentials limit the effect of a compromised maintainer account.

The official Redis incident update is the primary source for the findings and required action. The verified state is reassuring: Redis found no tampered release and completed reproducibility checks for the Terraform provider. The immediate task is narrower and concrete. Update the APT or RPM trust configuration wherever packages.redis.io is used, test a clean rebuild, and avoid unnecessary rollbacks of packages and images that Redis has already verified.

https://redis.io/blog/security-incident-redis-development-systems-122026/
