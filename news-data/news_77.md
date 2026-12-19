AWS published detailed implementation guidance on December 17 for the custom test templates added to the next generation of AWS Resilience Hub. The feature lets platform and SRE teams compose their own resilience experiments from AWS Fault Injection Service actions instead of relying only on AWS-defined Availability Zone, dependency and multi-Region scenarios.

A template can contain up to 10 actions, including waits, arranged on a timeline. Supported examples include an RDS cluster failover, API throttling, container CPU stress and packet loss to a named domain. Each action can run for up to 12 hours. This makes it possible to test compound failures such as a database failover followed by CPU pressure on the workloads reconnecting to it.

Teams choose a Single AZ, Single Region or Multi-Region boundary and define how success is judged. Recovery Time Objective mode requires alarms to return to healthy within the RTO from the service policy. Sustained health mode requires them to remain healthy for the entire test. One console limitation matters: RTO evaluation is not offered for Single Region templates.

The template does not contain fixed resource targets. At the start of a run, Resilience Hub discovers matching resources in the selected service and creates a fresh FIS experiment. That reduces duplication across services, but it also creates a verification requirement. AWS says an action with no matching resource is skipped, so a green result should not be accepted until the run report proves that every intended fault was actually injected.

Custom templates are versioned. Changing actions or evaluation criteria creates a new version, while existing tests continue to use the version on which they were created until someone updates them. For a platform team, that is useful governance behavior: a template can evolve without silently changing an approved production exercise. The trade-off is that version drift must be monitored across services.

Organization-wide sharing is available through AWS Organizations when trusted access is enabled and the management account or delegated administrator publishes the template. A sensible pattern is to keep a small centrally owned set for recurring risks, then let application teams add service-specific scenarios. Recreating every incident as a global standard would make the catalog difficult to review and expensive to run.

Permissions deserve separate design. Resilience Hub needs an invoker role with read access to discover the service. Each test also needs an execution role whose permissions cover the selected FIS actions. Cross-account targets require corresponding roles in each account. Those roles should be scoped by template ARN, tags and target boundaries where possible, because fault injection permissions are intentionally capable of disrupting resources.

AWS does not charge for creating custom templates. Runs use normal FIS action-minute pricing, and a custom run does not contribute to the test-run success-rate signal in the Resilience Hub score. That means teams should budget experiments independently and should not expect a successful custom scenario to raise the standard score automatically.

A practical first test should model one failure that has already caused an incident or near miss. Define a customer-facing alarm, a stop condition and a narrow non-production target. Run the individual fault first, then add sequencing only after observability proves when each action started, which resources it reached and whether recovery completed within the expected window.

Before moving to production, export the template version alongside the application's deployment record, confirm that alarms measure user impact rather than resource health alone, and rehearse emergency stop permissions. A failed experiment is useful evidence. An experiment that targeted nothing, watched the wrong alarm or could not be stopped is only operational risk with a pass badge.

https://aws.amazon.com/blogs/mt/custom-test-templates-validate-resilience-your-way-with-the-next-generation-of-aws-resilience-hub/
