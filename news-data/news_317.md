Browsertime released version 29.17.0 on January 1. The project's GitHub release notes point to a change in the HTTP Archive files it records from Firefox through WebDriver BiDi. The recorder now fills in missing redirect targets from the Location header. Reports built from these captures can show where a redirect leads.

When Firefox has not supplied a content size and the response is uncompressed, Browsertime can infer the size from the received bytes after subtracting the headers. The project keeps the size at zero for compressed responses whose decoded size is unavailable. That matters for tools that add up resource sizes or flag large images. A zero in this field can represent missing size information.

To check a performance dashboard after upgrading, capture a staging page that redirects once and loads both a small uncompressed image and a gzip response. Verify that the report shows the redirect target and records a size for the image. Keep the compressed response in the fixture so a future reporting change does not mistake an unavailable decoded size for an empty body.

https://github.com/sitespeedio/browsertime/pull/2738
