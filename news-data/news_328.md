The Trade Desk's advertiser API change notice sets January 2, 2027, as the deprecation date for the audiences field at the root of its GraphQL API. The documented replacements start with an advertiser or partner and request audiences within that record. The notice gives a deprecation date for the old field but lists no removal date.

In the advertiser example, the old operation passes the advertiser ID through a filter on the audience list. The replacement uses the ID to select the advertiser first. That changes both the input type in the documented query and the location of the list in the response. A client with generated types should regenerate them from the new operation and check any code that reads the old top-level result.

For an integration that syncs several advertisers, run the new operation against two accounts with different audience lists and compare the IDs returned for each. Include an advertiser with an empty list in the test. A sync job should distinguish a successful empty result from a failed lookup before it clears locally stored audiences.

https://open.thetradedesk.com/advertiser/docsApp/AdvertiserNews/news/doc/UpgradeSupport
