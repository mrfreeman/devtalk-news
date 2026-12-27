Mend released Renovate 45.55.0 on December 26. The project's GitHub release notes list a change to Terraform lock file maintenance. When Renovate refreshes the provider selections in .terraform.lock.hcl, it now checks the configured minimumReleaseAge as well as the version constraints. It can select an older eligible release and leave the lock file unchanged when all matching releases are still within the waiting period.

Renovate resolves provider versions itself for this job. Its documentation lists release timestamps for providers in the public Terraform and OpenTofu registries. If you use another registry, review how your configuration handles missing timestamps before relying on an age rule.

A seven-day rule gives platform teams a simple test. Run lock file maintenance on a test repository where yesterday's provider patch and an older patch both satisfy the version constraint. Check which version Renovate actually records in the lock file. A regular dependency update pull request exercises a different path, so checking one of those alone would miss this change.

https://github.com/renovatebot/renovate/releases/tag/45.55.0
