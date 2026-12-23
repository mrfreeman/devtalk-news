Eclipse Theia 1.78 lets browser-only apps open folders on the user's computer. EclipseSource announced the release on December 22. The feature uses the File System Access API in supported Chromium-based browsers and allows an editor built with Theia to work with a real project directory while running entirely in the browser.

Users choose a folder from the File menu and grant access through the browser. Theia remembers the selection, and after a reload it can prompt the user to grant access again. The release also improves how browser-only builds load compatible web extensions. Which extensions a user can run depends on what the app bundles at build time.

One use case is an internal editor for updating configuration files. Start with a disposable project directory, open it in your browser-only build and save a change. Check that the file on disk changed, reload the tab and test what happens when the user declines to grant access again. Repeat the test in a browser that lacks the folder picker so you can see whether the app gives users a clear way to continue. Test any bundled extensions against the local folder, especially commands that save or rename files.

The release also moves Theia's server-backed apps from Express 4 to Express 5. The migration guide flags older wildcard patterns that can throw when a custom route is registered. If your product has a custom backend as well as a browser-only edition, run a startup smoke test against the actual deployed route configuration, then check a typical deep link and asset request. The browser-only folder feature and the server migration affect different builds and need separate tests.

https://eclipsesource.com/blogs/2026/12/22/eclipse-theia-1-78-release-news-and-noteworthy/
