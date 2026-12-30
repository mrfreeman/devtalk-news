Google Cloud announced request tags in preview on December 29 for Firestore in Datastore mode and Firestore with MongoDB compatibility. The tags let teams break down usage by the code path that sent a request, even when an API and a batch worker use the same database and touch the same records.

The Datastore client can attach default tags to every request it sends. Tags on individual operations are added to those defaults. With the MongoDB API, applications pass a tag through the command comment, or use a structured comment to send several tags. Google Cloud keeps up to 50 valid tags per request and can silently ignore malformed tag data, so a successful database operation alone does not confirm that its tags were recorded.

A team investigating a spike could label its interactive order lookups and nightly reconciliation separately, then check in Usage Insights whether each label appears before rolling the change out. A small set of stable labels for services and operations makes recurring spikes easier to compare. Per-request IDs and customer identifiers belong outside these tags.

https://docs.cloud.google.com/datastore/docs/release-notes
