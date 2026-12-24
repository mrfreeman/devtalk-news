Cloudflare announced on December 23 that Workers can host gRPC methods directly and make calls to existing gRPC services. The Workers changelog says the runtime supports all four gRPC method types, from unary calls to bidirectional streams. An existing native client can keep using its Protocol Buffers schema and HTTP/2 transport while a Worker takes over an individual method.

For incoming native traffic, enable gRPC on the zone and use TLS on port 443. Cloudflare converts the incoming request to gRPC-Web for the Worker's fetch handler, then converts the response back and restores the final status in HTTP/2 trailers. The Worker can also call a native upstream server by requesting outbound conversion. Cloudflare's documentation calls for disabling message compression on native clients that call a Worker.

A useful migration test is a stream that uploads chunks and receives an acknowledgement for each one. On a deployed Worker, let a native client send a chunk and wait for its acknowledgement before sending the next. Sending every chunk up front would still pass if the transport delivered replies only after the upload finished. Direct gRPC-Web and Connect requests to the Worker are half duplex, according to Cloudflare's documentation.

Give the same test a failure case. Have the handler return a non-OK gRPC status after acknowledging a chunk and check that the client receives that final status. Cloudflare's local development server runs the handler without native gRPC conversion, so run the transport and status checks against the deployed endpoint.

https://developers.cloudflare.com/changelog/post/2026-12-23-grpc-on-workers/
