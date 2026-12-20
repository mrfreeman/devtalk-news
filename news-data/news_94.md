Docker Hub added visible security metadata for container images on December 18. Search results and repository listings can now indicate that an image has attached signatures, software bills of materials or provenance attestations, while each tag can expose the underlying records in a dedicated Security metadata tab.

The change improves discovery at the point where engineers choose an image. Previously, a publisher could attach supply-chain evidence to an image, but a consumer often needed registry tooling or prior knowledge to find it. Docker Hub now marks images with metadata in search and repository views, adds a green indicator beside relevant tags, and shows a count of attached items in the repository security summary.

On a tag page, the new tab offers two views. The table lists each item's type, digest, size and annotations. The raw view exposes the descriptors as JSON. This makes it possible to inspect what is attached without pulling the image or manually exploring registry manifests.

Docker documents three storage patterns that the interface can discover. It recognizes attestation manifests embedded by BuildKit in an image index, OCI referrers such as those used by Docker Hardened Images, and attestations published as neighboring tags. That coverage matters because registries have accumulated several conventions for associating evidence with an image.

The most important limitation is explicit in Docker's documentation: Docker Hub displays metadata as the publisher attached it, but does not validate that a signature is cryptographically valid or determine who signed it. A shield, green dot or populated metadata tab therefore means evidence is present. It does not mean Docker has established trust in the publisher, the build environment or the contents.

That distinction should shape how teams use the feature. During exploration, the indicator can help engineers prefer images that expose an SBOM and provenance. Before admission to a production environment, automation should still verify the signature with a tool such as Cosign or ORAS, compare the signer identity with an approved policy, and bind the result to the exact image digest that will be deployed.

A tag name is not a stable verification target. Tags can move, so a valid check performed against one digest says nothing about a later image published under the same tag. A safer workflow resolves the tag to a digest, retrieves the metadata linked to that digest, verifies signatures and policy claims, and deploys the same digest after the checks pass.

An SBOM also answers a narrower question than many teams assume. It describes packages or artifacts reported as present or used during the build. Its existence does not prove that the list is complete, current or free from vulnerable components. Consumers still need vulnerability analysis, licensing checks and an assessment of how the image is configured at runtime.

Provenance is similarly useful only when its claims can be trusted. It can describe how and where an image was built, but an unsigned or unverified statement is just data supplied by a publisher. Policy gates should check the attestation type, expected builder identity, source repository, build parameters and subject digest rather than accepting any provenance object.

For publishers, the practical next step is to make the visible metadata useful rather than merely present. Docker BuildKit can generate SBOM and provenance attestations during a build and attach them when the image is pushed. Teams should decide which provenance level is appropriate, ensure private build arguments or secrets are not exposed in published metadata, and test the resulting tag page after release.

A minimal rollout can use one non-critical repository. Publish an image with an SBOM and provenance, confirm that Docker Hub associates both records with the intended digest, inspect the raw descriptors, and then run the same verification commands used by the deployment pipeline. If the browser and automation disagree, investigate the manifest layout before relying on the indicator.

The feature can also improve code review. A pull request that changes a base image can include the resolved digest and a short result from automated metadata verification. Reviewers then see both the dependency change and the evidence checked by the pipeline. The Docker Hub page remains a convenient human inspection surface, while the policy decision stays reproducible in code.

Organizations should avoid turning metadata presence into a binary security badge. A repository with a valid signature but no useful identity policy may be less trustworthy than an unsigned internal image produced by a tightly controlled build system. The right rule depends on the threat model, but every rule should distinguish presence, cryptographic validity, signer authorization and content policy.

The new interface is therefore best understood as visibility, not certification. It lowers the cost of finding supply-chain records and gives developers a clearer signal before pulling an image. It does not replace verification, vulnerability management or digest pinning.

Docker Hub's December 18 release notes are the primary source for the launch. Docker's security metadata documentation defines the supported attachment formats, the table and raw views, and the warning that Docker does not validate signatures or signer identities.

https://docs.docker.com/docker-hub/release-notes/
