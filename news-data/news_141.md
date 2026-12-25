GNU Coreutils 9.13 shipped on December 23. In the release announcement on GNU's info-gnu mailing list, the maintainers report speedups of up to 14 times for wc -m on ASCII input and up to seven times on UTF-8 input. They also report that cut -c can run up to ten times faster in UTF-8 locales. For small inputs with a known size, cat now uses a simpler copy path that avoids large buffer allocations.

For a log-processing job that spends time counting characters or extracting fixed-width fields, test both versions with the same locale and a representative file. Include multibyte text in the fixture and compare the output before timing the full pipeline. A benchmark of wc -m alone can show whether character counting sped up. Timing the whole job shows whether storage, decompression or another stage still sets the pace.

The stable source release is available as xz and Zstandard archives. If a build script constructs the upstream download name with a tar.gz suffix, it needs to use one of the formats published for 9.13.

https://lists.gnu.org/archive/html/info-gnu/2026-12/msg00009.html
