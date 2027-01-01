Briar Systems released Mach 8.30.0 on January 1. The project's release notes say that the initializer now sets new Windows x86-64 projects to target x86-64-v3, a CPU baseline that requires AVX2 among other extensions. Mach 8.29.0 had made the same change for new Linux x86-64 projects earlier that day. Both changes apply to newly generated settings, so upgrading the compiler alone leaves existing project settings in place.

The release notes also describe a startup check for builds that target extra CPU features. On Windows x86-64 and macOS, programs using the standard runtime from mach-std 11.20 or newer can report missing CPU extensions and exit with status 126. Linux added the check in 8.29.0. That diagnostic can help explain why a build will not start, but the target settings still determine which machines the binary can run on.

For a command-line tool that ships to mixed hardware, test the packaged binary on the oldest supported CPU or on a virtual machine configured to expose the same features. For example, a clean build on a modern CI runner can pass its tests while the same executable fails to start on an older Windows host. If that host is part of the supported fleet, remove the generated x86-64-v3 setting and verify that the rebuilt executable starts there.

https://machlang.org/news/mach-8-30-0/
