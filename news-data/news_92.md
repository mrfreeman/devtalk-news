AWS released Transform CLI 3.27.0 on December 17 with native AWS Signature Version 4 authentication for remote Model Context Protocol servers. The change removes a common integration layer for teams that expose internal MCP tools behind AWS Identity and Access Management.

A remote server definition can now select SigV4 authentication and provide the AWS service signing name and Region. The CLI signs each MCP request with the same AWS credentials it uses for its other AWS operations. An MCP endpoint protected by AWS IAM authorization, including one published through Amazon API Gateway, can therefore receive authenticated calls without a separate signing proxy.

The endpoint must use HTTPS. SigV4 support also does not grant access by itself. The active AWS identity still needs permission for the target resource, and the service name, Region and endpoint must agree with the backend configuration. A valid signature made with an unauthorized role should still be rejected by IAM.

For platform teams, the practical benefit is fewer credential-handling components. A local wrapper or proxy previously had to accept an MCP request, obtain AWS credentials, sign the outbound call and forward it. Native signing lets the CLI use the normal AWS credential chain directly, so temporary credentials from a developer profile, workload role or session can remain within the existing AWS security model.

The release also adds an mcp-config option to the main atx command and to custom transformation execution. It can supply a server configuration for one invocation instead of relying on the user-wide configuration file. The value can reference a local JSON file or contain the JSON configuration directly.

Per-run configuration is particularly useful in CI. A pipeline can select a restricted MCP server set for one repository or transformation without mutating a shared home directory. It also makes parallel jobs less likely to overwrite each other’s settings. Passing raw JSON on a command line may expose configuration through process listings or build logs, so a permission-restricted file is the safer default when the configuration contains sensitive endpoint details.

A sensible rollout begins with a least-privilege IAM role dedicated to the MCP endpoint. Test a successful call, then test an explicit deny, an expired temporary session, a wrong Region and a wrong service signing name. These negative cases matter because a connectivity check alone cannot distinguish correct authorization from an endpoint that was accidentally left open.

Teams should also check clock synchronization and retry behavior. SigV4 validates request time as part of the signature, while MCP clients may retry failed tool calls. Logs should preserve the AWS request identifier and the MCP operation name without recording session credentials or the full authorization header. That gives operators enough context to separate signature errors, IAM denials and application failures.

Version 3.27.0 includes several changes beyond MCP authentication. Transformation definition downloads no longer fall back to an Amazon S3 address when the AWS Transform endpoint does not support a download. Artifact retrieval behaves the same way. The command now reports the endpoint error instead of silently switching transport paths.

That change may expose assumptions in existing automation. A job that appeared to work only because of the fallback can now fail immediately. Before upgrading a critical modernization pipeline, run one representative analysis and artifact download through each configured AWS endpoint and verify that the role can use the supported path.

The agent editor also fixes pattern replacement when a regular expression can match an empty position, such as a line boundary or lookbehind used for insertion. Earlier behavior could terminate the session. The new implementation completes valid replacements, preserves emoji boundaries and refuses an operation that would match more than 10,000 empty positions or leave half of an emoji sequence behind.

This is more than a cosmetic fix for automated code changes. Empty-position expressions are common when inserting imports, annotations or configuration lines. A failed agent session can leave uncertainty about whether a file was partially modified. Teams that use pattern replacement in repeatable transformations should add a repository diff check after the upgrade and keep the normal rule that generated edits must be reviewed before merge.

The do-not-learn flag for local analysis and remediation commands is fixed as well. A local run that opts out of knowledge-item extraction now keeps that choice when a remediation is retried. Remote analyses, remote remediations and scheduled runs reject the flag because their work executes on remote infrastructure. Organizations with data-governance requirements should confirm which execution mode they use instead of assuming the same option applies everywhere.

Cancellation behavior is tightened for transformations running on a customer’s AWS Batch or Amazon EC2 infrastructure. Cancelling a remediation now prevents jobs that are still waiting to start from launching later. Existing stacks receive the correction on their next update. Operators should still verify the state of running compute and any produced artifacts after cancellation rather than treating a CLI acknowledgement as proof that all work stopped.

Failure messages now give a more actionable escalation path for timeouts, configuration failures, missing reports and unsaved results. They direct users to open an AWS Support case with the relevant analysis, remediation or job identifier. That does not fix a failed transformation, but it should reduce the time spent searching for the identifier needed to investigate it.

AWS documentation lists 3.27.0 as the latest Transform CLI release. Because the update changes authentication, download routing, editor behavior and cancellation, it is best tested as an operational upgrade rather than adopted only for the MCP feature. Pin the version in automation, validate one end-to-end transformation, and record the IAM role, endpoint and configuration source used by the run.

The AWS Transform CLI version history is the primary source for the release date, supported configuration and fixes. The main engineering change is clear: remote MCP servers behind AWS IAM can now participate in Transform workflows without a custom signing proxy, provided the endpoint uses HTTPS and the caller’s existing AWS identity has the correct permissions.

https://docs.aws.amazon.com/transform/latest/userguide/custom-cli-versions.html
