The coreboot project has released version 26.12, with the source archive dated December 23 in its download index. The project's release notes list upstream support for Ampere Altra and Altra Max, with ADLINK Alva as the first board using the port. On Alva, Ampere's Trusted Firmware-A initializes memory before handing control to coreboot.

The release notes say a bootable image needs Ampere's firmware, settings for the board and a trusted signing key for the boot stage. A build can finish with those inputs missing and still produce an image that cannot boot. Teams evaluating the port should check their exact board and the required platform artifacts before scheduling a test.

For a lab evaluation, record how much memory the current firmware reports and which storage and network devices it discovers. Repeat the inventory after a cold boot and a reboot with the new firmware on a supported test board. A successful build establishes that the toolchain can produce an image. The boot checks establish whether that image brings up the hardware the operating system needs.

https://doc.coreboot.org/releases/coreboot-26.12-relnotes.html
