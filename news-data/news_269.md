The zip.js project released version 2.31.1 on December 30. Its GitHub release notes describe a fix for archives supplied as Base64 data URLs. The reader and the ZipFS import helpers now handle line breaks in the payload, percent-encoded characters and URL fragments. These variations can appear when an application passes an archive as an inline string through another system.

The pull request shows why this could fail even when the underlying ZIP was valid. The reader derived byte positions from the raw string. Whitespace counted toward those positions even though the Base64 decoder skipped it, so a later read could land at the wrong offset. This could make the archive directory appear to be missing.

A regression test can pass the same small archive to the importer as a plain data URL, a line-wrapped one and one with percent-encoded padding. Compare the extracted file names and bytes with those from the plain input. Opening an archive without an error is a weak check when the bug can also return incorrect data.

https://github.com/gildas-lormeau/zip.js/releases/tag/v2.31.1
