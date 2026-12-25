The Alliance for Open Media has published SVT-AV2 v0.1, the project's first official release. The release appeared on GitHub on December 25. The project provides both a library and the svtav2 command-line tool, with documented builds for Linux, macOS and Windows on x86-64 and Arm64.

The supported encoding structure is random access, which makes the release a candidate for offline video-on-demand tests. Low-delay and all-intra modes are experimental, and real-time mode is unavailable. The release notes also describe a change to one-pass variable bitrate encoding that expands the range of quantization settings the encoder can use after an unusually large frame overshoot.

A useful first test is to encode a small set of clips with both your current AV1 encoder and SVT-AV2. Include screen recordings, fast motion and footage with dark gradients. At a comparable visual quality, record output size and CPU time per minute of video, then decode the AV2 output in the playback stack you intend to use. Keep the existing delivery format while you measure whether the file sizes and encoding costs fit your workload and verify that the target players can handle the files.

https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1
