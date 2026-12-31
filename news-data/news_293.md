Vercel Labs released Zerolang 0.21.0 on December 30. The GitHub release notes describe a larger catalog of low-level routines, including code for image formats, color and audio processing. The project groups routines by purpose and keeps architecture-specific implementations in separate x86-64, ARM64 and wasm32 directories. The release adds tests that compare the behavior of media routines across architectures.

The release includes portable targets for Linux on ARM64 and macOS on Intel. The project documents a built-in AArch64 emulator for small Linux routines and static ELF64 binaries when the native execution helper is absent. It also provides a WebAssembly interpreter. Those options let a team run some checks on a developer machine before testing on the target hardware.

For an image routine used in several builds, feed each implementation the same small fixture and compare the dimensions and decoded pixel values. Include a case with an odd width to exercise edge handling. Run the same fixtures on the actual deployment targets before measuring throughput, since emulator timings describe the test environment.

https://github.com/vercel-labs/zerolang/releases/tag/v0.21.0
