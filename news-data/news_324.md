The PHP project's support calendar reached two deadlines on December 31, 2026. PHP 8.2 left upstream security support, and PHP 8.4 finished its active maintenance phase. The PHP Supported Versions page lists critical security coverage for 8.4 through December 31, 2028. PHP 8.5 and 8.6 are still in active support, which includes ordinary bug fixes as well as security fixes.

For a service still running 8.2, check which runtime actually executes each workload. An application can serve web requests from a newer PHP image while an older image still runs queue workers or scheduled jobs. If a distribution or hosting provider maintains its own packages, check that provider's support dates for the package you deploy.

A useful migration test is to run the same application and locked dependencies against the candidate runtime in staging. Check that the extensions loaded in production are present, send a representative web request, then process a background job using the image that will run in production. That catches an upgrade that succeeds for the web process but leaves a second runtime behind.

https://www.php.net/supported-versions.php
