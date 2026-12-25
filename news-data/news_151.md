In Zig's December 24 devlog, contributor Marc Tiehuis reported that a new floating-point parser and formatter had landed in the standard library on the development branch for Zig 0.18. The latest stable release is still 0.17.1. In one scientific-notation microbenchmark reported in the devlog, formatting fell from about 29 to 14 nanoseconds and parsing from about 19 to 17 nanoseconds. Those figures describe that benchmark workload.

Code that requests many decimal places can also get different output. A decimal such as 0.1 has no exact representation as an f64. With enough decimal places, the formatter can now print more of the value actually stored in the float. That can change the text in an export or a snapshot even when the numeric value read back from it stays the same.

For a tool that writes floating-point values to CSV, test a build from the updated branch against fixtures with long decimal output, very small values and values near a rounding boundary. Compare the exported text wherever a consumer expects an exact string. For consumers that only need the numeric value, parse the output and check that finite values round-trip at the precision the format promises.

https://ziglang.org/devlog/2026/
