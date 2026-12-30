Laravel published framework version 13.50.0 on December 29. The release notes on GitHub list a fix for cursor pagination on queries that combine conditions with orWhere. The first page could look correct, while later pages repeated rows or failed to reach the end of the result set. The fix is available in the Composer package on Packagist.

The linked pull request explains that the cursor predicate could bind to just one branch of an OR filter. In an issue list filtered to show items that are assigned to you or that you reported, for example, one group of matches could keep appearing after the cursor had moved past it. Laravel now groups the existing filter before appending the cursor predicate. It does this for the main query and each branch of a union.

If an endpoint uses cursor pagination with an OR filter, a first-page test can miss this bug. Seed rows that match each half of the filter, interleave their IDs and choose a page size that forces several requests. Follow the returned cursors and compare the collected IDs with the expected ordered list. That check catches duplicates and omissions without depending on the exact SQL the framework generates.

https://github.com/laravel/framework/releases/tag/v13.50.0
