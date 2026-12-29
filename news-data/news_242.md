The xtool project released 2.0.0-beta.6 on December 27. According to the project's GitHub release notes, the prerelease adds SwiftData macro support and fixes some linker errors. xtool builds iOS apps from Linux, Windows through WSL, and macOS. SwiftData uses macros such as Model to describe which Swift classes it can persist.

The toolchain update brings in SwiftData macro implementations through OpenAppleMacros and updates the Darwin linker tools. Teams that authenticate with an Apple ID need to sign in again after upgrading, according to the release notes.

Before moving a CI pipeline to the beta, try an end-to-end check with a small app. Build it with one SwiftData model on the same type of host your CI uses. Then install that build on a supported iOS device, save a record, and check that the record loads after a relaunch. The build checks macro expansion and linking. The device test checks whether the generated model works with the app's actual data store.

https://github.com/xtool-org/xtool/releases/tag/2.0.0-beta.6
