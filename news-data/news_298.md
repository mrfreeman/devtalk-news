ngrok tagged version 2.7.0 of its Go SDK on December 30. The project's GitHub changelog says the forwarder again uses cleartext HTTP/2, or h2c, when an upstream uses an HTTP URL and the application explicitly selects HTTP/2. Starting with SDK 2.1.2, that configuration forwarded over HTTP/1.1 instead, which could give a gRPC client a 502 response.

The upgrade also changes how the SDK handles the upstream protocol setting. An unrecognized value now returns a configuration error. Explicit HTTP/2 mode rejects WebSocket upgrades, so ngrok advises leaving the setting unset for upstreams that serve WebSockets. The module now requires Go 1.26 or later.

For a service that exposes gRPC and WebSocket traffic, a staging check should exercise both through the ngrok endpoint. Send a gRPC request to an upstream configured for HTTP/2, then open a WebSocket on a route with its upstream protocol left unset. A passing HTTP health check alone can miss both a protocol downgrade on the gRPC path and a rejected upgrade on the WebSocket path.

https://github.com/ngrok/ngrok-go/blob/v2.7.0/CHANGELOG.md
