Xberg released Tree-sitter Language Pack 2.3.0 on December 27. According to the project's GitHub release notes, the pack now draws 165 grammars from Grammar Grove forks. The update changes parse trees for languages including Svelte, VHDL and Jinja2, so queries written for older node names can produce different results on the same source files.

The Python binding now returns public dataclasses from Pack.process and Pack.configuration. Those results lack the to_json method, so callers that used that method need to update their serialization code. Applications that pass the pack's Language objects to their own Tree-sitter runtime need version 0.25 or newer. The project's Rust crate is published at version 2.3.0.

Before upgrading a repository indexer, run its existing queries on a small set of representative files and compare the extracted symbols and source ranges. A Svelte indexer, for example, could still parse a component successfully while losing captures for render calls. Check the symbol output itself alongside parser errors, and run any Python snapshot or export tests against the new return types.

https://github.com/xberg-io/tree-sitter-language-pack/releases/tag/v2.3.0
