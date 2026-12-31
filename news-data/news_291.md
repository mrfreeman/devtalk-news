The Rakudo team released version 2026.12 of its Raku compiler on December 26. The announcement marks the removal of the legacy compiler backend. RakuAST became the default in September's 2026.09 release and is now the sole implementation used to bootstrap Rakudo. The RAKUDO_RAKUAST environment variable is obsolete in this release.

The team published a source tarball for 2026.12. The compiler continues to support Raku 6.c and 6.d, with 6.d as the default. The release announcement gives March 2027 as the target for making language level 6.e the default.

A maintainer whose CI jobs previously toggled RAKUDO_RAKUAST can use compiler versions as the comparison points. Run the same suite against the project's last known-good Rakudo build and 2026.12, with the same language level in both jobs. For modules that extend the grammar or rely on compile-time behavior, keep a small test that compiles a consumer of the module as well as running the module's own tests. That can catch failures that only appear when downstream code is compiled.

https://www.rakudo.org/post/announce-rakudo-release-2026.12
