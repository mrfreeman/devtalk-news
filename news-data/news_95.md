Bun released version 1.5 on December 18 with an ahead-of-time compiler for JavaScript and TypeScript, a built-in type checker, linter and formatter, broader Vitest compatibility, HTTP 2 server support and a long list of runtime and build improvements. The release also includes breaking changes that make a controlled upgrade more important than its headline performance numbers suggest.

The new compile command turns application code and npm dependencies into a native executable. Bun says its Express benchmark started 3.5 times faster than the same application on Bun's just-in-time runtime and used 39 percent less peak memory. Those figures came from Bun's Linux x64 tests and describe a specific workload, so they should be treated as vendor measurements rather than a universal expectation.

Bun also reports production use in Claude Code version 2.1.339. According to the release post, ahead-of-time compilation reduced memory and CPU use by about 40 percent, improved startup by 20 percent and produced a binary that was 22 percent smaller. The comparison used interactive sessions from the busiest day of each release, which is useful context but not a substitute for testing another application.

Ahead-of-time compilation is not automatically faster in every dimension. Bun notes that a warmed just-in-time compiler can still win on untyped code, eval and dynamically created functions. In its examples, compiled Express and Fastify had lower steady-state performance in some cases even while startup and memory improved. For command-line tools, short-lived workers and frequently restarted services, startup and footprint may dominate. A long-running compute-heavy server needs its own load test.

The compiler also narrows some runtime behavior. It builds for the current platform, fails on type errors and defaults to a production build. The generated executable does not read environment files or Bun configuration by default. Dynamic imports can only load code included during compilation unless explicitly allowed, and files opened through filesystem APIs are not embedded automatically. Assets must be declared separately.

Some packages depend on runtime patching or module-loader hooks that the compiled form does not support. Bun specifically calls out OpenTelemetry automatic instrumentation as an example. Macros and breakpoints are unavailable as well. This makes the first adoption candidates relatively self-contained command-line programs or services with predictable dependencies, not systems that rely heavily on dynamic loading or agent-based instrumentation.

Bun 1.5's built-in type checker is a port of typescript-go. It reads TypeScript configuration, uses multiple CPU cores and targets TypeScript 7.1 regardless of the locally installed TypeScript package. Bun reports up to 3.7 times faster full checks than tsc 7.1 in its published suite. The tool has no language server, so editors continue to use their existing TypeScript integration.

That separation matters in practice. A project can receive one diagnostic set in the editor and another in a Bun 1.5 continuous integration job if the editor or repository is pinned to an older TypeScript version. The Bun checker has no switch back to TypeScript 7.0. Before replacing tsc in a required pipeline, compare diagnostics on the whole repository and decide which tool defines the team's compatibility contract.

The new linter includes 1,048 rules and can use existing ESLint or oxlint configuration. Without a project configuration, it applies recommended ESLint and typescript-eslint rules plus checks for Bun tests. The formatter and linter can target staged or changed files, which makes them suitable for a pre-commit path, but teams should first run them without automatic fixes and review the difference from their current tools.

Bun test can now execute many Vitest test files, reducing the friction of trying Bun in an existing project. Compatibility should still be verified per repository. Test runners differ in module loading, timers, environment setup and mocking behavior, and the 1.5 release changes several lifecycle rules.

One breaking change is that asynchronous assertions must be awaited. A test that starts an assertion and returns before its promise settles can now finish incorrectly or fail differently. Hook cleanup order and timeout behavior also changed in recent 1.4 releases covered by the upgrade guide. A useful migration check is to search for promise-returning matchers, timer callbacks and hooks that accidentally return a function or mock.

Production defaults are another upgrade risk. Bun serve and Bun build now assume production unless development is requested explicitly. That can change minification, dead-code removal, environment branches and debugging behavior. Build scripts that previously depended on an implicit development mode should pass their intended mode explicitly and compare output size, source maps and feature flags.

A top-level await that cannot ever settle now exits with code 13 instead of waiting indefinitely. This matches Node.js behavior, but it can expose scripts that used an unresolved promise only to keep a process alive. Servers, timers and other active handles still keep the process running. Operators should distinguish a deliberate daemon lifecycle from a program that is stuck during initialization.

The release also adds declaration generation for libraries, a library build mode, HTTP 2 support in Bun serve and new APIs for diffs, fetch sessions, glob imports and archive handling. Compression was rewritten and Bun reports large improvements for gzip and Brotli. These are separate features, and a team does not need to adopt all of them to evaluate the release.

A practical rollout starts by pinning Bun 1.5 in continuous integration while keeping the existing production runtime. Run the full test suite, compare type-checking results, build one native executable and verify its startup, steady-state throughput, memory, shutdown behavior and observability. Test the exact deployment operating system because the compiler does not provide arbitrary cross-platform output.

Then exercise configuration and failure paths. Confirm how secrets and environment variables reach the binary, whether required files are embedded or mounted, whether dynamic imports resolve, and whether tracing and profiling still work. Compare a cold start with a warmed process instead of reporting only one number. Keep the just-in-time build available until operational dashboards show the compiled form behaves as expected.

The Bun 1.5 release post is the primary source for the December 18 release date, feature list, benchmarks, compiler limitations and breaking changes. The main engineering opportunity is a smaller and faster-starting distribution for suitable JavaScript services and tools. The main risk is assuming that a native executable preserves every dynamic behavior of the original runtime.

https://bun.com/blog/bun-v1.5
