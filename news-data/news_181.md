The Gotenberg project released version 9.17.0 on December 26. The new built-in converter accepts formats including Word, Excel, PowerPoint, HTML and Markdown. The GitHub release notes describe a slim image that ships this converter and the PDF processing routes. Docker Hub lists a versioned 9.17.0-slim tag, and the project puts the image at about one quarter of the size of its full build.

The built-in HTML renderer skips JavaScript and supports a smaller set of CSS features than Chromium. A server-rendered invoice is a candidate for the slim image. If a browser script draws a chart in a report, keep that report on the Chromium route until the chart can be rendered before conversion.

Before switching an invoice service, compare PDFs from both converters using a fixture with enough line items to span several pages. Check totals, page breaks and font rendering. Capture the Gotenberg-Warnings response header as part of the test, since it reports features the renderer substituted or skipped.

https://github.com/gotenberg/gotenberg/releases/tag/v9.17.0
