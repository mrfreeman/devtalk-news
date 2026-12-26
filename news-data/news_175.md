The vLLM project released version 0.36.0 on December 25. Its GitHub release notes list a packaging change for the open source inference server. The published CUDA 13.2 wheels for Linux x86-64 and Arm64 now use the cp311-abi3 tag where the previous release used cp38-abi3. Both builds are available on PyPI.

The filename now matches the interpreter requirement the package already declared. Some compiled extensions use CPython APIs introduced after 3.8, including APIs added in 3.11. A script that builds a download URL by swapping only the version into an old wheel filename can therefore request a file that no longer exists, even on a supported Python runtime.

For an offline GPU image build, resolve the pinned version and hardware build when refreshing the mirror, then record the actual wheel filename and its digest in the build manifest. Test the upgrade from an empty package cache on the target architecture. A warm cache can let a build pass without exercising the download path that changed.

https://github.com/vllm-project/vllm/releases/tag/v0.36.0
