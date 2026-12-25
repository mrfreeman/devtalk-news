Tencent published the weights for Hy4.1 Flash on December 24. Its Hugging Face model card lists BF16 and INT4 checkpoints under the Tencent Hy License. The model accepts text and images, generates text, and supports up to 1,048,576 tokens of context. Tencent links deployment recipes for vLLM and SGLang.

The model activates roughly 12 billion of its 220 billion parameters per token. That number describes which weights are used for each token, while the serving stack still needs access to all the weights. The SGLang deployment guide puts the checkpoints at about 410 GiB on disk for BF16 and 201 GiB for INT4. Those sizes are separate from the memory needed for the runtime and its attention cache.

For a document-processing service, compare both checkpoints with the same scanned forms and long text attachments. Check whether each version extracts the correct fields, then repeat at the longest input size and concurrency you expect to serve. Record time to first token and peak memory alongside accuracy. That gives you a basis for choosing a checkpoint and a request limit that fit the actual workload.

https://huggingface.co/tencent/Hy4.1-flash
