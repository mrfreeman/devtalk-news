Gitea released 29.0.0 on December 28. The project's GitHub release notes list a private Terraform module registry in the self-hosted Git service. Teams can publish modules under a Gitea user or organization and have consumers select a version by its registry address.

Gitea's Terraform Module Registry documentation requires a valid HTTPS endpoint for discovery. Private downloads need package read access, while publishing needs package write access. The upload is a compressed tar archive with the module files at its root. If a pipeline currently reuses the source archive generated for a Git tag, rebuild that step from the module directory so the archive has the layout the registry expects.

The release also raises the minimum Git version on the server to 2.43. Check the Git binary available to the Gitea process before upgrading a bare-metal or custom image deployment. Then try publishing one internal module and fetching a pinned version from a clean CI workspace with read-only package credentials. That test exercises the archive layout, HTTPS discovery and package permissions before shared infrastructure depends on the registry.

https://github.com/go-gitea/gitea/releases/tag/v29.0.0
