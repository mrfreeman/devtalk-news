Sidero Labs announced general availability for Talos Hypervisor on December 23 with Talos Linux 1.15.0. Operators define VMs in a host's machine configuration and manage them through the Talos API or talosctl. The hypervisor works without a Kubernetes cluster. It uses KVM and QEMU, needs hardware virtualization enabled, and requires the libvirtd system extension in the Talos image.

The release adds Arm hosts and Linux bridge networking. A bridge is useful when the host needs to reach a service inside a guest. Each VM belongs to a single host. The open source release has no live migration or VM disk snapshots, and changes to CPU, memory or disks restart the guest.

A small build lab is one place to try it. Put a worker that needs its own kernel in a VM and check that the worker reconnects and the CI system requeues any interrupted jobs after a host reboot. Then recreate the worker on another host from the same configuration. If the guest keeps state, test recovering that state too. Rebuilding the VM definition and restoring its data are two distinct parts of recovery.

https://www.siderolabs.com/blog/talos-hypervisor-is-generally-available
