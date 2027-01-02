The OWASP cdxgen project released version 13.12.1 on January 1. Its GitHub release notes describe a change for teams that generate a software bill of materials from the image they deploy. The scanner can now read the dependency manifest that .NET embeds when it publishes an application as a single file. It reads the manifest from the executable without running the application. The implementation notes cover bundles from .NET Core 3 onward and describe limits on how much data the scanner reads.

The project illustrates the difference with an Ombi container image. Its previous scan found zero NuGet packages. The updated scan found 79 packages and two .NET runtime packs in that image. Those counts describe one image. Other images depend on what was actually published and what metadata the scanner can read.

To see what changes in CI, run both scanner versions against the same image digest and compare the reported package names and versions. Include a NuGet package that the application uses indirectly. If it appears only in the new report, you can investigate the change without guessing whether a separate application build added the dependency.

https://github.com/cdxgen/cdxgen/releases/tag/v13.12.1
