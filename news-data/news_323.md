Langfuse released version 4.108.0 on December 31. The project's GitHub release notes describe a change to the message timeline for LLM sessions. A divider between conversation turns now shows a token count and a dollar cost for the turn. Hovering over either figure opens its breakdown. Version 4.108.0 is available as a container image for self-hosted deployments.

The numbers come from observations linked to each trace. Langfuse can use cost data sent by the application or estimate cost from usage and its model pricing definitions. If a number looks unexpectedly low, check whether every model call sent usage data and whether the model name matches a pricing definition before treating the number as a saving.

For example, in a support bot session, a short follow-up might cost more than the opening question if the application resends a long history or makes another model call after a retry. The timeline shows which turn to inspect. Open its trace to see which calls contributed, then rerun the same conversation after a change to check whether the cost fell and the answer still meets the test case.

https://github.com/langfuse/langfuse/releases/tag/v4.108.0
