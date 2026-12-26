The LZ4 project released version 1.12.0 on December 25. The command-line compressor now writes linked blocks of 256 KB by default, down from independent blocks of 4 MB. A smaller block lets the compressor start emitting data sooner. Linking lets a block reuse data from earlier blocks in the same frame.

In the project's GitHub release notes, a test on the Silesia corpus with six threads on Zen 4 puts the wait for the first output byte at 4.1 milliseconds at compression level 1, compared with 21 milliseconds in 1.11.1. The release notes also report lower memory use in that pipe benchmark. The gain for a given service will depend on its input and how it streams data.

If a build job writes LZ4 archives for older or custom readers, run a compatibility test before changing the compressor version. Use a fixture large enough to produce several blocks and decode it with the reader you actually ship. A tiny file can pass because the CLI still marks single-block frames as independent. Keep -BI in the compression command where readers require independent blocks.

https://github.com/lz4/lz4/releases/tag/v1.12.0
