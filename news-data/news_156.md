Ruby 4.1.0 came out on December 25. According to the Ruby project’s release announcement, the default garbage collector can now collect each Ractor’s heap on its own thread. Ruby can still pause all Ractors when it needs a global collection. The runtime has dropped the experimental warning when creating a Ractor, but the project still classifies the feature as experimental.

This change is worth testing if you use separate processes to parallelize CPU-heavy jobs such as JSON parsing. Run the same input batch through your existing workers and a Ractor prototype at several worker counts. Record throughput, peak memory and tail latency, and include the cost of handing work to each worker. The project’s own JSON benchmark transfers strings without copying them, so an application that needs to copy its payloads may see a different result.

On Windows, the project now publishes x64 and ARM64 binaries built with Microsoft Visual C++ that support YJIT. Check your native gems and runtime build in Windows CI before adopting those binaries. ZJIT has a different support matrix in this release. The announcement lists it for macOS, Linux and BSD on x64 and ARM64.

https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/
