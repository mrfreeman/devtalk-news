Vercel said on December 24 that its Workflow Server is running in production on Nitro v3. The open source framework declared v3 stable on December 22. In its rollout post, Vercel also showed how the Nitro preset assigns memory, maximum execution time and deployment regions to individual routes when it builds the application.

That lets a team give a report generation endpoint more time to finish while placing an order API in the same region as its database. Proxy rules have a separate behavior to account for. Vercel says a simple proxy rule can become a CDN rewrite, sending the request straight to the upstream service. That request skips the Nitro function and its middleware. Proxy rules that set custom upstream request headers stay on the server.

Before moving a proxy route to the CDN, exercise it in a preview deployment with the same request headers and authentication cases as production. If a Nitro middleware currently adds an upstream header or rejects requests without a session, verify where that behavior will run after deployment. A successful response from the upstream service alone cannot distinguish the two paths.

https://vercel.com/blog/nitro-v3-on-vercel
