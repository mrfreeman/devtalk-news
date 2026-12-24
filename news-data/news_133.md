The Node.js project published version 27.0.0-alpha.0.5.0 on December 23. Its release notes introduce two filesystem constants for calls that set a file's access and modification times. UTIME_NOW tells Node.js to use the current time for that argument. UTIME_OMIT leaves the corresponding timestamp alone. The new values work with path-based, file-handle and symbolic-link timestamp methods.

Consider a package extractor that restores the archived modification time on a file it has just written. It can supply that time and pass UTIME_OMIT for the access time. A read-then-write implementation would fetch the access time first and pass it back with the new modification time. If another process updated the access time between those calls, the extractor could overwrite the newer value. Asking the timestamp operation to omit that field removes the need to read it first.

The release includes preview builds for Windows, macOS and Linux. Library maintainers can exercise the new path in a separate CI job while retaining their existing implementation for supported Node.js versions that lack the constants. A focused test can set a known access time, change only the modification time, then check both fields using the precision of the runner's filesystem.

https://nodejs.org/en/blog/release/v27.0.0-alpha.0.5.0
