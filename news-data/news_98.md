Qlik introduced new Projects and Async actions REST APIs on December 18 for automating Qlik Talend Cloud data integration projects. Both live under the data-pipelines namespace and replace the older Data integration projects API as the direction for new integrations.

The change does not create an immediate migration deadline. Qlik says the existing API remains supported and is not yet deprecated, and detailed migration guidance will follow. That gives teams time to compare behavior instead of swapping endpoint paths inside a production pipeline without tests.

The most visible simplification is project import. One asynchronous import operation now accepts both YAML project packages and legacy JSON packages. The older split between a synchronous legacy JSON import and a separate asynchronous import is removed from the new API surface.

Asynchronous means the initial response is only an acknowledgement. An accepted operation returns HTTP 202 plus an asyncActionId, with the status location also available from the Location header. Automation must poll the Async actions endpoint while the state is PENDING or EXECUTING and examine the final result before starting dependent work.

This detail changes how a deployment job should report success. Receiving 202 is not evidence that a project was imported, validated or prepared. A reliable job should persist the action ID, apply bounded polling with backoff, handle terminal states explicitly and record the final response for audit and recovery.

Status records are retained for about 60 minutes after an action finishes. A later 404 means the status is missing or no longer available, not that the requested operation failed. Pipelines that need durable evidence should save the terminal result rather than depend on the Qlik endpoint as permanent history.

Project validation also requires a careful success check. For project preparation and validation, a top-level COMPLETED state means the operation finished, but individual tasks may still be failed, canceled or skipped. The taskProgress counters determine whether all selected tasks succeeded. The detailed query option can return per-task state and errors when they are available.

An action ID describes an import, validation, preparation or recreation request. It is not a data task run ID. Starting and stopping tasks uses the Projects API, while task readiness, the latest run and historical run state are exposed through separate project and task endpoints. Mixing these identifiers can make an orchestrator wait on the wrong lifecycle.

The new workflow can validate package definitions before deployment, then validate an entire project or selected tasks before preparation. This is especially useful when YAML was edited programmatically or generated with an AI tool. Qlik notes that import itself does not perform the standalone definition check, so validation must remain an explicit pipeline stage.

Import has destructive semantics that deserve a staging test. Tasks in the package are created or updated by ID, while existing target tasks whose IDs are absent from the package are deleted. If an import fails, Qlik restores the project to its previous state, but teams should still compare the exported task inventory with the target before promotion.

Bindings are another deployment boundary. The target project must have its export variables saved with values appropriate to the target tenant or space. Import uses those saved bindings instead of values embedded in the package. A promotion job should therefore verify connections and identifiers separately from the package content.

Dataset recreation needs an explicit guard. Preparing an individual task with allowRecreate enabled can drop and recreate existing datasets. Unless that outcome is intended and reviewed, automation should set allowRecreate to false and treat any recreation request as a higher-risk operation.

The import endpoint is documented in Qlik's Tier 2 rate-limit class at 100 requests per minute. Polling every action aggressively can consume capacity without making the server finish sooner. Exponential backoff, a total deadline and a small amount of jitter are safer defaults for parallel CI jobs.

A practical migration can begin in shadow mode. Export a non-production project, validate the package, import it into a non-personal target space of the same project type, and compare the resulting task inventory and bindings. Then run project validation and confirm both the action state and taskProgress counters before preparing anything.

Teams should also test expired status handling. A job can persist the action ID and terminal result, then simulate losing its worker after the Qlik status record has expired. The recovery path should surface an unknown outcome for investigation instead of silently retrying an import that might already have deleted or replaced tasks.

The Qlik Developer Portal is the primary announcement and API reference for the December 18 change. For engineers, the useful improvement is not only the cleaner namespace. It is the chance to make validation, deployment and long-running operation status explicit in the same automation model.

The safest adoption order is to update the state machine before changing endpoints: distinguish acceptance from completion, save terminal results, inspect task-level failures, and protect recreation and task deletion. With those controls in place, the new APIs can make project promotion more predictable without forcing an immediate cutover from the supported legacy API.

https://qlik.dev/changelog/286-data-pipelines-apis/
