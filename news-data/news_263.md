NestJS released version 12.8.0 on December 29. The release notes describe a fix for gRPC streaming calls that could end with RESOURCE_EXHAUSTED even as the client was reading. A handler that emits rows in batches from a database cursor can briefly fill the response queue between reads. That was enough to fail some calls starting in version 12.5.0.

The transport now starts a 30-second timer when the queue exceeds maxPendingResponses, which defaults to 1,000. The timer clears if the queue returns to the configured threshold or below. A backlog above 100 times the configured threshold can still end the call immediately. Teams with a low custom threshold will hit that hard limit sooner.

An upgrade test can use a large export and a client that reads slowly but steadily. Check that the client sees every row in order and that server memory stays within budget. Repeat with a client that stops reading while the producer keeps emitting rows, and check that the call terminates under sustained backpressure. Together, the checks show whether the stream survives a temporary backlog and whether the server reclaims resources when a client stalls.

https://github.com/nestjs/nest/releases/tag/v12.8.0
