The PostgREST project released version 18.0 on December 25. Its GitHub release notes describe a compatibility change for clients that ask the API for a total row count. The server now accepts exact counts by default. A request for a planned or estimated count returns HTTP 400 with error code PGRST130 unless the server has enabled that mode in db-count-allowed.

The distinction matters on large tables. A planned count uses PostgreSQL's planner estimate. An estimated count uses an exact count up to a configured threshold and falls back to the planner above it. Changing every client to exact counts can add work to requests that only need an approximate total.

Before upgrading, replay a first-page request from a screen that displays the total number of results. Use the same headers as the production client, including any that an SDK adds. Check both the status and the total in Content-Range. If the screen needs an approximate count, enable the mode it requests and repeat the check on a representative table. Screens that only offer a next-page control may be able to omit the total altogether.

https://github.com/PostgREST/postgrest/releases/tag/v18.0
