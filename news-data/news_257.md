Alibaba's Qwen Code project released version 0.34.0 on December 29. The Qwen Code release notes on GitHub describe a change to one-shot CLI runs. With JSON or streaming JSON output, the CLI now emits a final result when a run ends early because it exceeds a budget, reaches its turn limit or is cancelled. Those cases could previously leave a caller with empty output or a stream that ended without a result.

The linked implementation notes document two details for automation. A run that receives SIGTERM now exits with code 143, while Ctrl-C still produces 130. A budget limit keeps exit code 55. The change applies to one-shot runs. Sessions that take streaming JSON input, as the SDKs do, keep their existing behavior.

For a CI wrapper, capture the process exit status alongside the last result record. A run can emit its successful result and receive SIGTERM while finishing cleanup, leaving a successful result paired with exit code 143. A regression test that terminates the process after the result arrives can verify that the wrapper preserves both the completed output and the fact that the process was interrupted.

https://github.com/QwenLM/qwen-code/releases/tag/v0.34.0
