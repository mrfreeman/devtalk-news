Resend added Domain Connect link retrieval to its API, CLI and MCP server on December 29, according to the Resend changelog. An application can request a link after creating a domain in Resend. The link opens the DNS provider with the required records filled in for the domain owner to review and approve. This workflow was already available in the Resend dashboard.

The API reports whether it can generate setup links for the domain's provider. If it can, the response identifies the link for mail records and can include a separate link for a tracking subdomain. If the provider is unsupported, the response contains no links, so the application still needs a way to show users the required records.

For an onboarding flow, keep the setup action and the verification status separate. A customer might close the provider page before approving the records, and Resend checks DNS asynchronously. Use Resend's verification status to decide when to enable sending. Test the flow with one supported provider, one unsupported provider and a customer who returns before they finish setup.

https://resend.com/changelog/domain-connect-api
