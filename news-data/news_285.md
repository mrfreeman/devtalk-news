CoinGecko changed the default time window for its onchain wallet trades and token transfers endpoints on December 30, according to the CoinGecko API changelog. When a request omits both date bounds, a wallet with activity in the past seven days still gets that recent window. If the wallet has been quiet for seven days, the API can now return a seven-day window ending at its most recent recorded activity. The same request previously returned an empty result in that case.

The endpoint reference documents an exception for trades. When callers opt in to anomalous trades and leave both dates unset, the trades endpoint still uses the past seven days. Both endpoints accept an explicit start and end together, with a maximum span of 30 days per request.

Consider a job that alerts on transfers from the past hour. A nonempty response from an unbounded request can now contain a transfer from weeks ago. Give each polling run a fixed start and end, keep that interval while paging, and base the alert on the transaction timestamp. A regression test with a wallet whose last transfer was several weeks earlier can catch any code path that still treats a nonempty response as evidence of recent activity.

https://docs.coingecko.com/changelog
