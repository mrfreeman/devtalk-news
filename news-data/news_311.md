Amazon Web Services set January 1, 2027 as the retirement date for Developer Support, Business Support and Enterprise On-Ramp. The AWS Support end-of-support notice says all three plans remain available in AWS GovCloud (US). For Enterprise On-Ramp customers affected by the cutoff, AWS scheduled automatic moves to Enterprise Support during contract renewals or in batches throughout 2026.

The transition for Business Support is different. AWS's support FAQ says existing Business Support accounts do not move automatically to Business Support+. In the standard AWS account model, Business Support+ is priced per account, with a monthly minimum of 29 US dollars. A platform team with multiple accounts should check which ones have active coverage before assuming one subscription covers the entire fleet.

For an on-call team that files cases from its incident tooling, verify coverage using the same account and role that the tool uses. A read-only DescribeCases request can check whether the integration can still reach the AWS Support API without creating a ticket. Handle SubscriptionRequiredException separately from permission failures, and record who can open a technical case if an account loses access. That gives responders a path to escalate before the next incident.

https://docs.aws.amazon.com/awssupport/latest/user/support-plans-eos.html
