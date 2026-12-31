Base44 added a checkpoint notification to its outbound webhooks, according to its December 29 developer changelog. An active endpoint that subscribes to checkpoint.created.v1 receives an event when an app version is saved. The event includes the app ID, the checkpoint ID and the time of the save. Base44 labels the event beta and advises against relying on it in production.

A checkpoint can come from an edit made through the AI chat, a manual save, a restore or a sync from Git. Saves on private branches are excluded. The event can arrive before the preview finishes building, so receiving it only confirms the save. Base44 exposes a separate event for publication.

A team piloting an internal version history could store the app ID and checkpoint ID in its own database. Use the event ID to recognize retries and the saved timestamp to order the records. Base44 can deliver the same event again if the receiver times out, and an older retry can arrive after a newer save. Persist the event before acknowledging it, then update the version history in a background job.

To test the integration, save two checkpoints and replay the older event after both have been recorded. The history should still show two saves, with the newer one at the top. A preview check belongs in a separate step that waits until the build is ready.

https://docs.base44.com/developers/references/outbound-webhooks/events/checkpoint-created-v1
