Google for Developers lists January 1, 2027 as the discontinuation date for the Custom Search JSON API. Google had already closed the API to new customers. The retirement affects applications that fetch web or image results from a Programmable Search Engine through this JSON endpoint.

The documentation points to Vertex AI Search for searches across up to 50 domains. For applications that need to search the wider web, Google directs developers to a separate inquiry for its full-web search offering. The search scope matters when choosing a replacement. A support portal that only searches product documentation has different requirements from a research tool that looks for material across the web.

A migration test should cover the response fields the application actually uses. For example, replay a set of representative queries through the replacement and check pagination, snippets and image results where they appear in the product. Give provider errors a separate path from successful searches with zero matches so that an unavailable endpoint does not quietly produce an empty results page.

https://developers.google.com/custom-search/v1/overview
