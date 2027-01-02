The StarRocks project tagged version 4.2.2 on January 1. The patch in its GitHub repository fixes distinct counts when the analytics database merges partial aggregate states. When there are no non-NULL values to count, affected merge functions now return zero, matching the result of the corresponding aggregate on the original rows.

The distinction matters for materialized views that store intermediate aggregate states so reports can combine them later. A query can ask for a distinct count without explicitly merging states, and the query planner can rewrite it to use such a view. StarRocks added regression tests for that path and for direct merges, including HyperLogLog and Theta sketch counts.

For a dashboard that counts distinct visitor IDs by campaign, test a campaign that has events but no known visitor IDs. Compare the count on the raw events with the same query when its plan uses the materialized view. Both should show zero. Check any filters or alerts that treated a NULL count as missing data, since a zero can now reach a different branch of that logic.

https://github.com/StarRocks/starrocks/commit/8bda67368f77b62b2f1af6b8a41e823f1bfcdeab
