GraphQL.js 17.2.0 is available on npm. The project's GitHub release notes list a new execution hook named beforeCompleteListItem. It runs when the executor starts completing an indexed item, including items backed by promises, nested lists and streamed results. The callback receives the item's response path and the resolver information for the field that returned the list.

The timing matters for metrics. Completion can start before a promised item has resolved. A streamed item discarded before completion starts will never trigger the hook. A count from this callback measures item completions started. Use response or stream metrics to count results actually delivered to clients.

A practical first use is to increment a request-local counter and record the total when the request or stream ends. Test it with a query that returns teams and each team's members, since the top-level list can be small while the nested lists account for most of the items. Keep the callback synchronous. The implementation treats a returned promise as an item error, so collect the count in memory and leave asynchronous metrics export outside the hook.

https://github.com/graphql/graphql-js/releases/tag/v17.2.0
