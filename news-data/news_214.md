Mirko Brombin announced the Sinty Desktop release candidate on December 26. The project’s getting-started guide describes how to add the desktop to an existing Linux installation and choose it at login. The session includes a shell and a set of desktop apps. Underneath, Sinty uses a modified version of the labwc Wayland compositor with additions for tiling, window previews and visual effects.

The project lists x86-64 packages and reports clean-system tests on Fedora 45, Ubuntu 26.10, Solus 4.9 and several other distributions. The NixOS module is maintained by the community. The installation guide lists Debian 13 and Ubuntu 26.04 among the systems that have yet to be tested. The project also offers a desktop-only package for testers who want to start without the bundled apps.

For developers who ship a Linux desktop app, a useful first test is to run the same app build on the same host under Sinty and your usual session. Try opening a file through the system picker, dragging content between windows and moving a window between displays with different scaling. Keeping the app and host fixed helps narrow down which failures warrant a closer look at the new session.

https://sinty.dev/get-started/
