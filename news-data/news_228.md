The Oxc project released Oxfmt 0.85.0 on December 28. Its GitHub release notes describe a new notice in the Prettier migration command. If the old configuration lacks the relevant plugins, the command flags TOML, Astro and Svelte as formats Oxfmt may pick up after the switch. Previously, a team could migrate its configuration and see files change that Prettier had never formatted.

The notice is based on the Prettier configuration. It does not scan the repository for matching files or add exclusions to the generated configuration. The same release also lets Oxfmt format standalone GraphQL files containing only comments, such as files that consist entirely of import directives used by GraphQL tooling.

To keep a formatter migration reviewable, run the new formatter in check mode over the intended paths before applying its changes. For example, a monorepo might want to format hand-written TOML while excluding generated fixtures with ignorePatterns. Put the configuration switch and any bulk formatting changes in separate commits so reviewers can see which files were newly brought into scope.

https://github.com/oxc-project/oxc/releases/tag/oxfmt_v0.85.0
