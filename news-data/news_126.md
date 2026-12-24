The Rust project released 1.101.0 on December 24. Its GitHub release notes mark Cargo's trim-paths profile setting as stable. Set trim-paths to object in the release profile in Cargo.toml to remap source path prefixes in compiled executables and libraries. The setting is off by default. The all mode also remaps paths in compiler diagnostics, including JSON messages. Editors and other tools that consume those diagnostics may have trouble opening the remapped locations.

A team publishing a Rust CLI can build the same revision in two different checkout directories using the same toolchain, lockfile and target. Compare the resulting binaries and inspect a panic or backtrace from each build. This test can show whether the checkout path was contributing to different artifacts. Investigate any remaining differences separately. Cargo's profile reference notes that linkers can embed paths outside rustc's control.

If the build includes debug information, Cargo can write a companion file ending in .trim-paths.json. It maps sanitized paths back to the original paths so a debugger can find the source. Check the contents of the release archive and keep that file with internal debugging materials if you need to keep the build paths private.

https://github.com/rust-lang/rust/releases/tag/1.101.0
