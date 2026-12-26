The Gin Web Framework project released version 1.13.0 on December 26. It brings the HTTP QUERY method from RFC 10008 to the router and requires Go 1.26 or later. The version also gives servers started through Gin's Run helpers 10 seconds to read request headers by default.

The routing change matters even if you have no plans to expose QUERY. A catch-all route registered with Any will now match that method as well. If the application already registers a dedicated QUERY handler on the same path, Gin will panic while building the routing table. A startup test that constructs the full router can catch this before a deployment rolls out.

For a search endpoint with several filters, QUERY gives clients a way to send those filters in the request body while keeping the request read-only. Before making it part of a public API, send a request through the same gateway and middleware used in production and check that the method and body reach the handler. A router test alone only exercises the part that Gin controls.

https://gin-gonic.com/en/blog/news/gin-1-13-0-release-announcement/
