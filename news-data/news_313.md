The go-openapi project tagged spec 1.0.6 on January 1. Its GitHub release notes point to a change in how the Go library expands references in Swagger 2.0 documents. When callers supply both an in-memory root and the RelativeBase option, the expander now uses that location to resolve references to other files. Previously the process working directory could determine which file it opened.

The change applies to the expansion helpers for schemas, parameters and responses. A reference back to the root still uses the caller's in-memory document. This matters for a generator that modifies the root before it expands references, since the edits can be visible while sibling files are found next to the original spec. The released module declares Go 1.26.0.

For a build that reads an API spec from a subdirectory, run the same expansion from the repository root and from a separate build directory. Use a fixture with one reference to a sibling file and one to a definition added to the root in memory. Assert that both runs produce the same expanded shapes. If the upgrade changes an existing result, check whether the older build picked up a file relative to its working directory.

https://github.com/go-openapi/spec/pull/338
