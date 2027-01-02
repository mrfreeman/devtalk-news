Atlassian named January 1 as the start date for adding an IPv4 block to its cloud infrastructure. The Jira Software Cloud changelog assigns 131.162.88.0/23 to traffic going to Atlassian, including calls to its APIs. It assigns 131.162.90.0/23 to traffic coming from Atlassian, including webhooks and Connect lifecycle calls. Both ranges appear in Atlassian's published IP list alongside the existing addresses.

The direction matters if your integration works both ways. A service that reads Jira issues through a restricted outbound proxy needs to check its rules for connections to Atlassian. A webhook receiver behind a firewall needs to check its rules for incoming connections from Atlassian. A successful Jira API request exercises only the first of those paths.

For a staging check, send a Jira API request from the integration and trigger a webhook with a test issue. Confirm in each system that the request reached its destination. If you synchronize rules from Atlassian's IP list, verify the last successful sync and the rules it actually installed. This can catch a stale proxy or firewall even when another part of the integration is already up to date.

https://developer.atlassian.com/cloud/jira/software/changelog/
