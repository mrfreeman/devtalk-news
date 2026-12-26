InclusionAI, the AI team at Ant Group, uploaded Ling-3.3-flash weights to Hugging Face on December 24 and updated the model card on December 25. The card lists an MIT license, support for text, images and video, and a context window of up to one million tokens. The repository lists 53 weight shards and a total size of about 567 GB.

The card says the mixture-of-experts model activates about 25 billion parameters per token. That number describes which weights are used for each token. For deployment planning, the full checkpoint size matters for download and storage, while accelerator memory depends on how the serving stack places the weights and handles the request. The card shows an SGLang configuration for the full context on eight H200-class GPUs and gives vLLM setup instructions that start from a source checkout.

For a document-processing service, start with the actual mix of text and images the application receives. Measure time to first token and peak accelerator memory with one request, then repeat with several concurrent requests at the intended input length. That will show whether the published context limit fits the service's latency and hardware budget.

https://huggingface.co/inclusionAI/Ling-3.3-flash
