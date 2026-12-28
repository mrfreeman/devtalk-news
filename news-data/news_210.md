HashiCorp lists December 31, 2026 as the end of operations for HCP Vagrant, its hosted registry for virtual machine boxes. New box and registry creation ended on October 1, and support and maintenance ended on November 2. HashiCorp's deprecation notice says developers can continue to build and use boxes with the community Vagrant CLI and host the files on their own infrastructure.

A Vagrant box is the packaged image used to create a VM. A team that has already downloaded its box can miss a broken registry dependency on a developer laptop. The problem can surface later when a new hire runs the setup or when a CI runner starts with an empty box cache. Check the box names and pinned versions in Vagrantfiles and CI setup before the deadline, including the VM providers and CPU architectures that each job uses.

For example, if CI uses a pinned VirtualBox image, move the matching artifact to the replacement host and point the Vagrant configuration at that host. Keep the version metadata for workflows that select a pinned version. Then run provisioning from a clean environment and confirm that it downloads the expected artifact, boots the VM and runs a smoke test.

https://developer.hashicorp.com/hcp/docs/vagrant/hcp-vagrant-eol
