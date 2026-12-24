Supabase released Edge Runtime 1.84.0 on December 23. The project's GitHub release notes describe a new memory measurement in user worker shutdown events. The optional memory_used.accumulated_byte_seconds field estimates how much memory a worker held over its lifetime. The runtime samples V8 heap usage and external memory and treats each reading as constant until the next sample. Time spent idle between requests counts toward the total.

The existing memory fields still describe usage at shutdown. Two workers can end with the same reading while holding very different amounts of memory during their lifetimes. If a thumbnail worker keeps an extra 32 MiB of image buffers for 15 seconds after a request, for example, that adds about 480 MiB-seconds if the samples capture it. Clearing those buffers earlier may lower the lifetime total even when the final reading stays the same.

For a self-hosted deployment, replay the same traffic and idle gaps before and after a change, then compare shutdown reports for workers with similar lifetimes and request counts. Treat missing values as unavailable and keep a separate peak memory measurement. The samples can miss brief allocation spikes, and a worker has to shut down before its lifetime total becomes available.

https://github.com/supabase/edge-runtime/releases/tag/v1.84.0
