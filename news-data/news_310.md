Sim published version 0.9.93 of its workflow platform on January 1. Its GitHub release notes describe a reliability fix for connector syncs. A request can receive HTTP headers and then lose the connection before the body is complete. The connector now handles a drop during its buffered read using the retry budget. Previously a connection failure at that stage could end the sync even after a successful HTTP status.

The implementation buffers up to 8 MB per attempt. A response that advertises a larger size streams from the start, and a response that grows beyond the buffer streams the remainder. The caller handles failures once streaming takes over. The patch also makes cancellation passed in the fetch options stop the retry loop.

For a connector that imports JSON pages and downloads attachments, test those paths separately. Have a test server interrupt a small JSON response and verify the sync succeeds when a complete response arrives on retry. For a streamed attachment, verify that an interrupted download is surfaced to the caller and that the sync only records completion after the entire file arrives.

https://github.com/simstudioai/sim/releases/tag/v0.9.93
