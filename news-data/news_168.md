Arch Linux announced on December 24 that it will remove the gcc-libs package with its next GCC release. The project's news post says its official repositories have already migrated to individual runtime packages, including libgcc, libstdc++ and libgomp. Arch kept gcc-libs during the transition so other packages had time to update their dependency lists.

The immediate check is for maintainers with software in the Arch User Repository or an internal package repository. Inspect the package metadata for references to gcc-libs, then identify the runtime libraries the shipped binaries actually load. For example, a C++ command-line tool that uses OpenMP may need both the C++ runtime and libgomp. Test the package on a minimal Arch installation so libraries already present on a developer workstation cannot hide a missing dependency. If the software loads plugins at runtime, exercise those paths too.

Arch also points users to the Required By field in the output of pacman -Qi gcc-libs. That view can flag installed packages that still declare the old dependency, giving users a concrete package name to pass to its maintainer before the removal.

https://archlinux.org/news/gcc-libs-to-be-replaced-by-libgcc-libstdc-etc-by-next-gcc-release/
