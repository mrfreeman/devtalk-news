LangChain published langgraph-checkpoint-postgres 3.3.1 on December 29. The LangGraph release notes on GitHub say the synchronous and asynchronous Postgres savers can now prune threads that use DeltaChannel. Previously, a single such thread could cause a batch configured to retain the latest state to fail before any history was pruned.

A DeltaChannel reconstructs its value from a snapshot and subsequent writes. The updated saver keeps the checkpoints needed to reconstruct the latest state. An older checkpoint that remains after pruning can still return incomplete values, and the implementation notes warn against pruning a thread while two runs overlap on it.

A useful rollout check is to take a staging copy of a completed thread and record its latest channel values before pruning. Read the same state afterward and confirm that the next run sees the expected values. Check how much history remains on threads with and without snapshots, since a thread with no snapshot can still need a substantial chain of writes. If a team relies on older states for debugging, keep that history outside the cleanup policy.

https://github.com/langchain-ai/langgraph/releases/tag/checkpointpostgres==3.3.1
