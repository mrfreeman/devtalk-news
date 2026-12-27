The sitespeed.io project released 44.8.0 on December 27, and the version is available on npm. According to the project's GitHub release notes, the report now groups long tasks by whether they occurred before or after First Contentful Paint, when the browser first displays content from the page. Where the browser supplies Long Animation Frame data, the report names the scripts involved.

The summary timeline also links each thumbnail to the full-size image. In a checkout test, the image can help distinguish a page still showing a loading screen from one that has rendered the form. If the report points to a script running before the first paint, compare repeated runs in the same browser and network profile before and after deferring that script in a test build.

This release also changes how some advice is scored, including the rule for page titles longer than 60 characters. If your CI uses the overall advice score, rerun the previous build with 44.8.0 before comparing scores. That gives you a baseline under the same reporting rules.

https://github.com/sitespeedio/sitespeed.io/releases/tag/v44.8.0
