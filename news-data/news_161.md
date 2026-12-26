The mold 3.1.0 release notes on GitHub add two binary formats to the linker. The version published on December 24 can produce Mach-O binaries for Arm64 and x86-64 macOS and PE binaries for x86-64 Windows. The project labels both ports beta. On macOS, Clang can select mold as its linker. On Windows, the project documents mold-link.exe and mold-lib.exe for build systems including MSBuild, CMake and Cargo.

A useful first comparison for a native application is to time just the relink on each host. Build the object files once per platform, then feed the same inputs to the existing linker and mold. Repeat with the same build settings. A clean build can hide an improvement at the link step if most of its time goes into compiling source files.

Check the artifacts as well as the timings. For a desktop app that ships a plug-in, start the packaged app, load the plug-in and confirm the debugger can resolve symbols for a crash in test code. Those checks cover parts of the release pipeline that a successful link alone leaves untested.

https://github.com/rui314/mold/releases/tag/v3.1.0
