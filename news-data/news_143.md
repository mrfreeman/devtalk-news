Vite released version 8.4.6 on December 24. The project's GitHub release notes list a fix for hot module replacement in bundled development mode. If an edit finished while a page was still connecting to the development server, that page could keep running old code until the next edit or a manual refresh.

The change gives a connecting page the server's latest build state so it can tell whether it missed an update. This matters when a file changes during a page reload or when a browser test edits a fixture before the hot-update connection is ready. Both timings can leave a test looking at stale code even after the server has processed the edit.

If a browser test edits a file and expects the page to update, assert that the rendered content reaches the new value. Exercise the reload case as well as a page that is already connected. A fixed delay can hide a timing problem on a fast local machine while the same test still fails on a busy CI runner.

https://github.com/vitejs/vite/releases/tag/v8.4.6
