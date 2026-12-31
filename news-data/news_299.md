ApexCharts tagged version 8.11.0 on December 31. According to the project's release commit and licensing documentation, a production page that renders a chart without a license key can now log a console warning. It appears once per page. The 8.11 update leaves the chart itself unchanged.

The documentation describes a separate change for version 9.0, scheduled for February 2, 2027. Charts on keyless production pages will show a small ApexCharts badge, including in PNG and SVG exports. The vendor also says the Community License eligibility threshold drops from 2 million to 1 million US dollars on February 1. Its terms include revenue, operating budget, funding or equivalent resources, with rules for related entities. The browser warning indicates that the chart ran without a key. Eligibility is determined by the license terms.

For applications that render charts in both the browser and server-side exports, a useful upgrade check is to load a production build on a staging hostname and generate an export from the same chart. Check the browser console with 8.11.0 and compare the rendered output when evaluating 9.0. That covers both the initial page and the files users may embed elsewhere.

https://apexcharts.com/docs/licensing/
