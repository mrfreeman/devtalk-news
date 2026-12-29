The rust-analyzer project published version 0.3.3170 on December 28. Its GitHub release notes list a fix for two editor actions on a derive applied through cfg_attr. Expand Macro can show the generated code, and Go to Definition can follow the derive to its definition. The release page supplies prebuilt language-server binaries.

A crate might use cfg_attr to derive Serialize only when a Cargo feature is enabled. The contributor's patch explains that the old lookup stopped at the surrounding conditional attribute. With the feature active, the language server can now resolve the derive inside it.

If a conditional derive still looks broken in an editor, compare the editor's enabled Cargo features with those used by the build. Open the same type with the feature enabled and try both editor actions. Cargo can successfully compile a feature combination that the editor is currently missing. Matching those settings makes it easier to tell whether the problem is in the macro, the workspace configuration or the language server.

https://github.com/rust-lang/rust-analyzer/releases/tag/2026-12-28
