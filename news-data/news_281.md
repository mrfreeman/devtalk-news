The Gleam project released version 1.20.0 on December 30. In the official release announcement, language creator Louis Pilfold describes a new check in gleam publish. The tool compares the library being published with its previous release and warns when the public API change calls for a different version bump. The stable release is available on GitHub.

The check can flag changes beyond a removed function. It also checks whether an API still supports the same compilation targets. For example, a caching library might keep a function's name and signature while replacing its implementation with one that runs only on Erlang. The library's own Erlang tests could stay green while a JavaScript consumer can no longer build. The publishing warning gives the maintainer a chance to catch that break before a consumer picks up the update.

The release also changes what the CLI will publish to Hex. It turns down new 0.x releases and directs authors of experimental packages toward release candidates or Git dependencies. Teams that share early versions through Git can pin a commit in gleam.toml so each test run uses the same revision.

For maintainers shipping on both Erlang and JavaScript, the version warning is a reason to check downstream builds on both targets before publishing. It checks the public API. A change to behavior, such as a new default cache expiration, can still matter to callers even when the type signatures and supported targets stay the same.

https://gleam.run/news/banning-zerover-and-verifying-semver/
