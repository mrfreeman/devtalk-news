Cloudflare's December 31 changelog adds IP address functions to Basin SQL, its query engine for Apache Iceberg tables. The functions accept IPv4 and IPv6 values stored as strings. Queries can normalize those strings, tell which IP version they represent and test whether an address belongs to a CIDR range.

A request dashboard that groups raw strings can count the same IPv6 address twice when two log collectors write it in different formats. Group by ip_normalize to count the requests under one address. Keep a separate counter for malformed and missing values if the dashboard also tracks ingestion quality. Both produce NULL when passed to the normalizer.

The subnet check, ip_in_cidr, takes a string literal for the range. That works for a report with a fixed subnet, while a query that looks up a different prefix for each row needs another approach. Include IPv4-mapped IPv6 strings when testing a migration from an existing parser. Basin SQL treats those strings as IPv6, so an IPv4 range will not match them.

https://developers.cloudflare.com/changelog/post/2026-12-31-ip-address-and-hash-functions/
