Hono released version 5.0.6 on December 26. The project's GitHub release notes describe a fix for routes that use both its ETag middleware and server-sent events. The middleware used to read the entire response body before sending it. On a connection designed to stay open, the browser could wait indefinitely for the first event.

The middleware now skips automatic ETag generation for responses with the text/event-stream content type. It still respects an ETag set explicitly by the handler. This change is specific to server-sent events. Other streaming responses can still wait for the body to end when the same middleware generates an ETag. Version 5.0.6 is available on npm.

A dashboard that streams build progress can test the upgrade with two requests. Open the event feed and check that the first progress update arrives while the connection stays open. Then revalidate a regular JSON response on a route with the middleware and check that an unchanged response still returns HTTP 304. Together those checks cover live delivery and cache behavior.

https://github.com/honojs/hono/releases/tag/v5.0.6
