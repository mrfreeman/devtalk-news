AWS released Smithy Go 1.33.0 on December 28. According to the project’s GitHub release notes, the runtime now decodes responses in the AWS Query, EC2 Query and REST XML protocols with a parser built for those formats. The change replaces the Go standard library XML decoder on those response paths. EC2 Query also skips a second parsing pass that the previous implementation performed.

The pull request for the parser reports about 5.5 times faster decoding in a same-day comparison of its AWS Query benchmark cases. That measurement covers deserialization. The release also changes how the runtime handles XML lists and maps. It now reports a decoding error discovered between entries, and it rejects a map entry that lacks a key or value.

If a Go service spends noticeable CPU time reading CloudWatch metric responses, check which Smithy Go version the application actually resolves. Then benchmark the same saved responses on both versions with the same Go toolchain. Compare the decoded values and allocation counts as well as elapsed time. A separate end-to-end measurement can show how much of the decoder improvement reaches the application when network time is included.

https://github.com/aws/smithy-go/releases/tag/release-2026-12-28
