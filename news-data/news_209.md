Asahi Linux said in its December 27 progress report that it is shipping KVM patches for the Apple M3 family in its own kernel. KVM provides hardware acceleration for virtual machines on a Linux host. The patches extend workarounds already used on M1 and M2 to account for Apple's interrupt controller and CPU performance monitoring hardware. The project has submitted the M3 changes to upstream Linux.

The Asahi installer currently lists support for M3, M3 Pro and M3 Max Macs. Its device matrix still lists the M3 Ultra Mac Studio as unavailable through the installer. Developers evaluating the change should check both their Mac model and the kernel they plan to run. The report describes patches shipping in Asahi's kernel, with upstream support still at the submission stage.

One practical use is testing a Linux service with a separate guest kernel on an M3 development machine. Boot an Arm64 guest with the hypervisor configured to require KVM, then run a small integration suite that exercises the guest networking or filesystem setup. Requiring acceleration makes the smoke test fail if KVM is unavailable, giving the team an early signal before it compares test runtimes.

https://asahilinux.org/2026/12/progress-report-7-4/
