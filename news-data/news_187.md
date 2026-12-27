Japan's National Institute of Informatics released LLM-jp 4.2 8B Thinking on December 25. The research center's release announcement links to the weights on Hugging Face, including FP8 and GGUF variants. The model has about 8.6 billion parameters. The repository lists a 5.5 GB download for the 4-bit GGUF file and 17.2 GB for the BF16 GGUF file. The 32B-A3B and 33B models are planned for later release.

NII reused the pretrained checkpoint behind its 4.1 8B model and changed the post-training, adding reinforcement learning. In the institute's own evaluation across five categories, the average score rose from 55.45 to 67.14. The institute describes the release as a research model and advises teams to evaluate it for their use case.

For a local assistant that answers questions about Japanese technical manuals, try the same short and long passages on both GGUF builds. Compare whether each answer identifies the right passage, how long it takes to respond, and how much memory the runtime uses. The download size covers the model file. Leave room for the runtime and the attention cache as the input gets longer.

https://llmc.nii.ac.jp/topics/llm-jp-4-2-8b/
