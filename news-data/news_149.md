Neon announced query-driven sync on December 23 and included it in its December 24 changelog. A Neon Realtime client can open a subscription without downloading the full starting result. The application loads subsets as it needs them, and a single subscription keeps the loaded rows current. The feature is in public beta and works with Neon Postgres 18 or 19 in supported regions.

The parent SQL query defines the scope of the subscription. In on-demand mode, it cannot have a top-level ORDER BY, LIMIT or OFFSET. Put the sort and page size on the reads that load each subset. Neon's announcement also points out that the change stream still covers the parent query, including rows the client has yet to load. A smaller first response therefore saves less bandwidth over time if writes are frequent across the subscribed dataset.

For an incident history screen, start with a parent query scoped to one service and load the most recent incidents first. In a staging comparison with your existing approach, measure bytes and time until the first page renders. Then scroll to the second page while one writer closes an incident on that page and another edits an unloaded record in the same service. Check the visible state after both commits and measure the traffic that arrives after the initial load.

https://neon.com/docs/changelog/2026-12-24
