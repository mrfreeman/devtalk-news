Xinference 5.2.0 reached PyPI on December 30. The open-source model serving platform can now preserve reusable prompt-prefix data when replicas are added or removed in supported Xavier deployments, according to the Xorbits release notes. The notes list support for vLLM, SGLang and TensorRT-LLM replica changes. Reusing the key-value cache can save the inference engine from processing the same prompt prefix again.

Cache handoff during a replica change and cache reuse during an in-place reload are distinct features. The release also adds GPU cache reuse for compatible vLLM and SGLang reloads. That path depends on the engine and its configuration. The package now requires Python 3.11 or newer, so teams upgrading a Python 3.10 deployment need to update the interpreter first.

To test the benefit in staging, warm a model with requests that share a long system prompt, change the replica count, then send another batch with the same prefix. Compare cache hits and time to first token before and after the change. A batch with a fresh prefix gives the team a baseline for general serving latency.

https://github.com/xorbitsai/inference/releases/tag/v5.2.0
