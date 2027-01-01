Project AIRI released version 0.17.3 on January 1. Its GitHub release notes describe a history for recipes, the saved sets of instructions and steps an assistant can reuse. The history view highlights changes within prose and shows line differences in code. If a proposed edit is waiting for approval, users can compare it with the current recipe and accept or reject it from that view.

The implementation keeps up to 50 entries for each recipe on the device. Restoring an older entry makes its content current and records the restore as a new entry. That makes it possible to review the change that led to a rollback even after restoring the earlier steps.

For example, consider a recipe that summarizes a weekly engineering log. If an edit drops the step that includes unresolved incidents, the comparison should make that omission visible before approval. After restoring the earlier version, run the same sample log again and compare the resulting sections. The history shows which instructions were in effect, while the sample run checks what the assistant actually produces.

https://github.com/moeru-ai/airi/commit/2befcb35d2aa598c3468fa98420fe3c0f5f64ccb
