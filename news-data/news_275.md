The Gotenberg project released version 9.18.1 on December 30. Its GitHub release notes say LibreOffice 26.8.4.1 stops loading linked stylesheets when it converts HTML. A conversion can still return a PDF, but the missing styling can change page breaks, table widths or other parts of the layout. Gotenberg points developers who need linked CSS to its Chromium HTML route or its built-in HTML converter.

The release also changes font substitutions for Office documents on the LibreOffice route. When fonts such as Aptos or Segoe UI are absent, it now selects replacements closer to those used by Gotenberg's built-in converter. Fonts that teams install themselves still take priority. The project's Chromium and slim images ship without LibreOffice, so the change in its HTML handling applies to deployments that use that engine.

For a service that renders invoices from HTML, keep an example with a wide table and a deliberate page break. If it currently goes through LibreOffice, try the Chromium route with the HTML and stylesheet attached in the same request. Compare the page count, line wrapping and totals against an approved PDF. An HTTP success check alone would miss a stylesheet that failed to load.

https://github.com/gotenberg/gotenberg/releases/tag/v9.18.1
