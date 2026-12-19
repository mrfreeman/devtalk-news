Atlassian added a read-only archive status to Jira Cloud issue responses on December 18 and deprecated the product-specific audit records API one day earlier. The two changes affect different integration paths, but both matter to teams that synchronize Jira data into internal services, compliance stores or reporting systems.

Jira REST API v2 and v3 now expose a softArchived object inside the issue fields. It contains an isArchived boolean and, for archived issues, an archivedBy user in the same shape as the assignee field. The archivedBy property is omitted when an issue is not archived, so clients should treat it as optional rather than expecting a placeholder value.

The field is returned by default from Get issue and Bulk fetch issues. Jira Software issue APIs and issue webhooks also include it, while Get fields lists it as the system field Archived. Archive and unarchive events in an expanded issue changelog use the same softArchived identifier.

This is an additive API change, but additive does not always mean operationally invisible. Clients with strict response validation, generated models that reject unknown properties or database mappers that assume every nested value exists can still fail. A safe rollout is to replay representative responses through contract tests and make unknown fields tolerable before the change reaches every tenant.

For synchronization services, the new value closes an important gap. An archived issue could previously remain in a local search index or operational dashboard and look active unless the integration inferred its state through a separate path. Consumers can now label archived work explicitly, exclude it from active queues and preserve it in historical reporting without deleting the local record.

Teams that need a narrow response can request only softArchived or exclude it through the fields selector. The value cannot be changed through Create issue or Edit issue. Apps that archive or restore work must continue using the dedicated archive and unarchive endpoints. Viewing the field requires the same permission as viewing the issue.

Webhook consumers should still design for delivery retries and ordering. An archive event and a later update can arrive close together, so the local write should be idempotent and compare event time or changelog position before replacing state. A periodic reconciliation against the issue API remains useful for records that missed a webhook.

The second change needs a longer migration plan. Atlassian deprecated the Jira audit records endpoint in favor of the Workspace Events API. No removal date has been set, but from May 31, 2027 the old endpoint will run through a compatibility layer on Atlassian's unified audit log platform.

The endpoint path, authentication, parameters and response structure are expected to remain available through that layer. Behavior can still change in ways that break real consumers. Record identifiers remain numeric but may no longer be sequential. Large or unbounded queries may become slower, time out or be redirected to an asynchronous flow. Free-text filtering can return different matches, and a time range may be applied when a request omits both from and to.

Those differences are especially risky for collectors that use the largest observed identifier as a cursor, assume a stable ordering or request an unlimited history on every run. A numeric ID should be treated as an opaque identifier, not as evidence that no event exists between two values. Collectors should set explicit time boundaries, use overlap between windows and deduplicate by a stable event identity.

Atlassian recommends replacing the Jira audit endpoint with Get workspace events, using Get event actions to discover supported Jira action filters and using asynchronous event queries for exports or large result sets. Responses from the deprecated endpoint will include Deprecation and Link headers, which gives platform teams a simple way to find remaining callers in gateway or client telemetry.

A practical migration starts with an inventory of every audit consumer and its assumptions. Run the old and new queries over the same bounded interval in a test environment, then compare event counts, action mapping, actor and target fields, timestamps and duplicate behavior. Differences should be documented before any compliance or security workflow switches its source of truth.

For exports, testing only small interactive queries is not enough. Teams should include a high-volume interval, simulate pagination and retries, and verify how an asynchronous result is resumed after a worker restart. Keeping the raw source event alongside the normalized record makes later parser changes auditable.

The immediate engineering assessment is split. The archive field is useful and low risk for tolerant clients, although strict schemas deserve a regression test now. The audit migration is real project work even without a removal date because the compatibility behavior starts on a fixed date. Waiting until May would leave little time to validate completeness, cursor semantics and large exports.

The Atlassian Jira Cloud changelog is the primary source for both updates. Integration owners can act now by accepting the new archive field, correcting any state models that treat archived work as active, and scheduling a dual-read audit test well before May 31, 2027.

https://developer.atlassian.com/cloud/jira/platform/changelog/
