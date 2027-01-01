Shopify's 2027-01 GraphQL Admin API is scheduled to become stable on January 1 at 17:00 UTC, under the company's quarterly release schedule. Shopify's release notes flag two changes for apps that synchronize store data. The version removes the automaticDiscounts query and changes how timestamp filters handle values written without a fractional second.

For automatic discounts, Shopify directs apps to discountNodes with the method filter set to automatic. The returned node wraps the discount in its discount field, so the change can affect generated types and code that reads the results. The removed query is still usable on supported older versions that include it.

For polling jobs, the new API treats a timestamp without a fraction as referring to the whole second. A filter that includes a fraction, even zero milliseconds, still compares against the exact instant. Test adjacent sync windows in a development store with an inclusive start and an exclusive end. Place records within the same second at the boundary, page through both windows and compare their IDs. That can catch gaps or repeats that a test with one record per second would miss.

https://shopify.dev/changelog/release-notes/2027-01
