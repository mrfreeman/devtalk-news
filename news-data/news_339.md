Less 4.11.1, tagged on January 2, removes the deprecation warning for built-in CSS compression. The Less.js changelog records the reversal. It applies to the lessc command line and to JavaScript builds that set compress to true. The option still strips unnecessary whitespace, and the change itself leaves the generated CSS unchanged. The maintainers say Less 5 will keep the option.

The patch also removes less-plugin-clean-css from the command-line help. The plugin is archived, and the Less maintainers found that its underlying minifier can drop rules written with native CSS nesting. The previous day's Less 4.11.0 release fixed a separate compiler issue that could make if() and a mixin guard treat the same condition differently, including comparisons with a parenthesized value.

A quick upgrade check is to compile a representative theme with the same options on both versions. Compare the generated declarations separately from whitespace, especially where a theme uses the same condition in a guarded mixin and an if() expression. If the build runs another minifier after Less, include a nested selector in the fixture and check that it survives in the final stylesheet.

https://github.com/less/less.js/blob/v4.11.1/CHANGELOG.md
