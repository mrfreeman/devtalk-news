Atlassian added a selectedIds parameter to its OAuth 2.0 authorization flow on December 28, according to the Atlassian OAuth 2.0 changelog. An app can pass site IDs, organization IDs or workspace ARIs to narrow the choices on the consent screen. The parameter accepts up to 50 identifiers of at most 128 characters each. Apps can repeat the parameter or send one comma-separated list.

The picker shows the intersection of the supplied list and the sites the signed-in user can already access. If that intersection is empty, Atlassian displays an error. Authorization links that omit the parameter keep their existing behavior.

This is useful for a support app whose settings already associate a project with a particular Jira site. When an administrator reconnects the integration, the app can pass that stored site ID and keep the picker focused on the intended site. Before shipping, test the reconnect flow with an administrator who can access the site and with an account that has lost access since the original setup. Keep a way to restart site selection from the app so an outdated mapping can be corrected explicitly.

https://developer.atlassian.com/cloud/oauth/changelog/
