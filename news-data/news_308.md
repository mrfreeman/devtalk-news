The llama.cpp project released version 1.3.0 on December 31. Its GitHub release notes list a persistent prompt cache for llama-server. With the experimental feature enabled, the server can write eligible entries to disk when they are evicted from RAM or during a normal shutdown. A later request with a matching prefix can reuse the saved state after a restart.

The disk cache starts disabled. It needs an existing directory and an enabled RAM cache. Reuse depends on a sufficiently long prefix match and compatible model settings. An abrupt process kill loses entries still held only in RAM. The server documentation also says the files contain prompt tokens and that large disk reads or writes can make other requests wait.

For a service that repeats a long system prompt, try a graceful restart with the same model and settings, then send another request with that prefix and a fresh user message. Measure time to first token with the disk cache enabled and disabled. Include unrelated requests in the test to see how disk activity affects them under load, and set a cache size limit if the server shares storage with other workloads.

https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0
