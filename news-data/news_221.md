Apitrace 15.0 shipped on December 27 with support for recording and replaying Direct3D 12 calls. The project's GitHub release notes list a new Direct3D 12 capture mode, and the release provides Windows packages for x86, x64 and Arm64. The project's support matrix lists capture and replay for Direct3D 12. State inspection and profiling are still outside its supported features for that API.

The release also changes how Apitrace records calls that create or destroy objects. It now preserves the order in which those operations occurred, which can reduce replay failures when several threads are involved. A new fixup command can repair ordering problems in older captures.

For a rendering regression that appeared after a driver update, capture the shortest scene that shows the problem. Replay the same trace on the same GPU with the previous and current driver versions. Keeping the recorded calls fixed helps determine whether the difference requires rerunning the application or is already reproducible during replay.

https://github.com/apitrace/apitrace/releases/tag/15.0
