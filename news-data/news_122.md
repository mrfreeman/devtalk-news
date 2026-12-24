Bun 1.5.0, released December 18, adds an experimental ahead-of-time compiler. The Bun 1.5 release notes show that bun compile can turn a JavaScript or TypeScript entry point and its imported npm code into an executable. The output bundles the Bun runtime and can run on a machine without a separate Bun installation.

The compiler builds for the operating system and architecture on which it runs. The documentation lists Linux, macOS and Windows on x64 and arm64. A team shipping a Linux service from Apple Silicon laptops should build and test the Linux executable on a matching runner. Code a dependency generates at runtime with new Function is interpreted, so a package that relies on runtime code generation can still have a hot path outside the compiled code.

Bun's Linux x64 benchmark measured 22 milliseconds to the first response for compiled Express and 78 milliseconds with Bun's JIT. In the same release notes, the compiled Express server handled fewer requests per second once the JIT warmed up. Those results describe the example workload.

For a service that scales to zero, build the same entry point twice with Bun 1.5, once with bun compile and once with the --no-aot flag. Replay the same requests against fresh processes and then repeat after warm-up. Measure time to the first successful response, peak memory and sustained throughput. Include a request that exercises a real serializer or validator. A health endpoint alone can miss the part of the service where most CPU time goes.

https://bun.com/blog/release-notes/bun-v1.5.0
