AWS released Control Tower Account Factory for Terraform 1.25.0 on December 18. The update expands what its AWS Organizations based account-vending path can configure, adds two optional Terraform supply-chain checks and makes AFT available in the AWS European Sovereign Cloud.

AFT is a Terraform solution for provisioning and customizing accounts inside a Control Tower landing zone. Version 1.25.0 matters mainly to platform teams that operate multi-account AWS estates. It does not replace the landing zone or its controls. It changes how the automation around account creation can prepare networking, validate governance and protect the Terraform runtime.

The organizations vending method can now create a VPC in every newly vended account. Administrators define the Regions, CIDR range, number of Availability Zones, private subnets per zone and whether public subnets are required through the aft_vended_account_network setting. AFT validates the network settings before account creation and treats a failed VPC stack as a failed account request.

This is useful for organizations that want a usable network baseline at the moment an account is handed to a team. It also creates a design responsibility. A centrally chosen CIDR plan must leave room for future accounts and avoid overlap with transit, peering and on-premises networks. A template that works for ten accounts can become expensive to repair after hundreds of accounts have been connected.

The new network option applies only to newly created accounts. AFT does not retrofit the VPC into existing accounts. The organizations method also leaves default VPCs in place unless a separate feature for deleting default VPCs in vended accounts is enabled. Platform teams should therefore test both the intended VPC and default-VPC policy before enabling the feature in production.

AFT 1.25.0 can also vend accounts into controls-only organizational units. These OUs have enabled controls but no enabled baseline. AFT waits for the controls to become active and then uses governance validation to check the result. Moving an existing account into such an OU is supported only when that account has no enabled baseline and AFT can assume its execution role.

That distinction is important during migrations. An OU name alone does not describe its governance state, and an account move is not equivalent to creating a fresh account. Teams should inventory enabled baselines and controls before changing the target OU in an account request. A dry run in a non-production landing zone is safer than discovering an incompatible baseline after an account has entered the vending pipeline.

The first new supply-chain option verifies the Terraform CLI downloaded by AFT CodeBuild projects. Administrators choose SHA256 or SHA512 and provide the digest for the selected Terraform archive. A mismatched download fails before Terraform runs. The digest must be updated whenever the configured Terraform version changes, so version bumps and checksum changes should be reviewed in the same pull request.

The second option enforces Terraform dependency lock files. When terraform_lockfile_enforcement is enabled, AFT fails account request and customization builds that lack a committed .terraform.lock.hcl file, and Terraform initialization runs in read-only lock-file mode. The lock files must contain checksums for linux_amd64, which is the platform used by the build environment.

Both security options are opt-in and disabled by default. Existing AFT template repositories may also ignore .terraform.lock.hcl files, so simply switching on enforcement can break every customization pipeline. The release notes tell operators to remove that ignore rule and commit the required lock files first. HCP Terraform and Terraform Enterprise integrations check that the file exists, but do not use the same local initialization behavior.

Checksums and lock files address different risks. The CLI checksum verifies the Terraform executable that AFT downloads. The dependency lock file pins provider selections and records provider package hashes. Enabling only one leaves the other part of the toolchain less controlled. Neither feature validates the intent of a Terraform plan or the trustworthiness of a provider, so review, provenance policy and plan inspection still matter.

The release also adds operational guardrails. Before creating or moving an account, the organizations method checks whether the OU baseline version is compatible with the landing zone version. When IAM Identity Center access management is enabled, requests remain queued until the Control Tower administrator role has the required managed policy or equivalent actions. A moved account now fails after 45 minutes if enrollment has not started and no baseline operation is active, instead of waiting for the entire request timeout.

For teams using the AWS European Sovereign Cloud, AFT 1.25.0 is now available there as well as in other supported AFT Regions. Availability does not remove architecture and compliance work. Repository hosting, identity, network egress, provider downloads and customization artifacts still need to match the organization's sovereignty requirements.

A practical rollout can start with one sandbox OU and one disposable account. Pin AFT to 1.25.0, commit the lock files, verify the Terraform archive digest in CI and test that a deliberately wrong checksum stops the build. Then validate CIDR allocation, subnet counts, default-VPC deletion behavior, governance checks and failure notifications before expanding the configuration.

Teams should also define recovery procedures. A failed network stack makes the account request fail, but the account may already exist. Operators need to know whether the next action is a retry, an account repair or cleanup. The same applies to a request held for missing Identity Center permissions: alerts should identify the policy gap without encouraging a broad administrator grant.

The AWS What's New announcement summarizes the four headline capabilities, while the AFT 1.25.0 release notes document the settings, migration caveats and failure behavior. The most valuable part of the release is not faster account creation. It is the opportunity to make a repeatable account baseline include network topology, governance validation and verifiable Terraform inputs from the first automated run.

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-control-tower-aft/
