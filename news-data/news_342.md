Milvus disclosed on December 31 that unauthorized Docker Hub uploads under its latest tags contained credential-stealing code. The advisory covers x86-64 images pulled from 09:08 UTC on December 22 until 02:52:45 UTC on December 31, 2026, using latest explicitly or leaving off the tag. Milvus confirmed affected images in its database, operator, backup and configuration-tool repositories. It also asks users to treat two other repositories, etcd and milvus-dev, as affected while it investigates. Official version tags were outside the reported scope.

Milvus restored the tags on December 31. That restores what the registry points to while leaving previously downloaded images, mirrors and images built from affected bases in place. The project advises teams that ran a suspect image to stop the workload, rotate credentials the container could reach and redeploy from a verified version or digest.

Start an inventory with the image digests recorded by running workloads and build pipelines. A private image can have a release tag of its own and still contain layers from an affected Milvus base. Check those builds as well as direct pulls, and retain the digest and relevant logs before replacing a suspect image so the team can trace where it ran.

https://milvus.io/blog/milvus-docker-images-security-advisory.md
