The Futhark project announced its 1.0 milestone on December 24 and published the compiler as version 1.0.1. The release post on the Futhark language blog explains what cleared the way for 1.0. GPU code generation can now handle nested parallel work where different iterations create temporary arrays of different lengths. Earlier versions could reject cases like this on the GPU even when the CPU backends could run them.

Futhark targets CUDA, HIP and OpenCL as well as multicore CPUs. The release post calls out WebGPU as a backend with remaining restrictions. GPU compilation also leaves an engineering question open. A workload that fits on the GPU can still spend a large share of its time moving data or waiting for the largest tasks to finish.

Consider a batch of windows of different lengths where each window is reduced to one number. Compare results with the CPU backend before measuring performance. Run one batch with similar window sizes and another with a few very large windows among many small ones. Measure the complete call with data transfers included to see whether the GPU helps on the distribution the application actually receives.

https://futhark-lang.org/blog/2026-12-24-futhark-1.0-released.html
