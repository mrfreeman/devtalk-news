Okinea Dev released vitepress-plugin-llms 1.16.0 on December 26. The project’s GitHub release notes describe two fixes for the Markdown that the plugin generates from a VitePress site. When a rewrite captures multiple path segments, the export now keeps the separators between them. Code groups that import snippets from multiple files now include all of those snippets. The release workflow published the package to npm.

The default llms.txt index also switches its top-level sections to H2 headings to support version 2.1 of the format. The index can declare a base URL for resolving relative links. When the plugin is using relative links, it can read that URL from the new baseUrl option or fall back to sitemap.hostname. A parser that looks for the old heading structure may need an update.

A useful upgrade check is to build a single guide with a nested route and a code group that imports both JavaScript and TypeScript examples. Fetch the guide’s Markdown through the generated index on a preview deployment and check that both examples are present. Open the link using the same index parser your tooling uses. That tests the actual path and content a consumer receives, even when the rendered VitePress page looks identical.

https://github.com/okineadev/vitepress-plugin-llms/releases/tag/v1.16.0
