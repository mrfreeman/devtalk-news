Supabase shipped the same local Edge Functions performance change in CLI 3.9.0-beta.7 and 4.0.0-next.171 on December 30. Both builds are prereleases on GitHub. Before executing a request, the local stack checks the functions directory for source changes. The new implementation can check up to eight entries at once within a directory, so edits are still picked up on the next request.

The Supabase CLI commit linked from the release notes describes a test with 2,000 files in one directory. The reported request latency fell by about 44 percent on the native runtime and 63 percent in Docker. The check still walks the source tree, and the maintainers reported smaller gains when the files were spread across many small directories. Timing for many simultaneous requests was roughly unchanged in their tests.

This change is most relevant to teams that make repeated local calls while testing a function in a repository with many files. To see whether it helps, compare repeated calls to the same function before and after the CLI update, with the same project files and runtime. Then change a shared helper and confirm the next call reflects the edit. That checks both the delay developers feel and the reload behavior they depend on.

https://github.com/supabase/cli/releases/tag/v3.9.0-beta.7
