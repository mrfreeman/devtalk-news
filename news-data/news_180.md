The Zealot project released version 7.0.0 on December 26. The self-hosted app distribution server now requires the channel_key parameter when a client checks for a debug file by binary or by UUID. The GitHub release notes say the lookup is restricted to the app associated with the channel and now returns the standard debug-file response. The release's Docker image publishing workflow completed successfully.

This matters for mobile build jobs that check whether symbols are present before uploading them. Update the caller to pass the key for the channel it is publishing to, and check any code that reads fields from the response. In staging, try a build with symbols already uploaded and a fresh build that needs an upload. A failed API call should surface as a CI error so the pipeline can distinguish it from a successful lookup that found no symbols.

The release also includes security fixes. The maintainers recommend upgrading deployments on versions 5.3.0 through 6.2.2 promptly, so plan the API caller changes alongside the server update.

https://github.com/tryzealot/zealot/releases/tag/7.0.0
