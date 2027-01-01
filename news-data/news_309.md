The fastlane maintainers published Xcodeproj 1.29.1 on RubyGems on December 31. The project's changelog lists two encoding fixes for the Ruby gem, which iOS teams use to inspect and modify Xcode projects. Project property lists are now read as UTF-8 regardless of the process locale. The same applies to xcconfig files opened by path, including configs loaded through an include.

This can surface in an Xcode run script or CI job that uses the C locale. A configuration can work locally and fail on that runner because even a comment with an accented character goes through the file reader. If an integration passes an already opened Ruby File object to the xcconfig reader, that object keeps the encoding assigned by the caller.

For a build whose versioning or signing step reads the project, add a small fixture with an accented target name and an included xcconfig with a Unicode comment. Run the existing Ruby step under the C locale and confirm it can reopen the project and resolve a setting from the included file. Check the version in the lockfile and the Ruby version on the runner before relying on the fix.

https://github.com/fastlane/Xcodeproj/pull/1089
