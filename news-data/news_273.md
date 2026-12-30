Hugging Face published huggingface-hub 2.9.0 to PyPI on December 30. Its GitHub release notes describe a new path for promoting files from Hub buckets into versioned repositories. Both the Python copy_files API and the hf cp command can copy large Xet files on the server. A release runner can pass the source and destination paths without downloading the checkpoint and uploading it again. The package requires Python 3.10 or later.

The destination repository must use Xet V2, and the Hub bucket guide limits server-side copies to the same storage region. The client reports an error for bucket copies targeting older V1 repositories. The Python API now exposes the repository storage version in its metadata. Files below 100 kB are committed as regular Git files.

For a model release job that stages checkpoints in a bucket, check the destination storage version before changing the transfer step. Try the new path with a representative checkpoint and a small configuration file in a test repository. Load both from the resulting commit with the same code that serves the model, then compare the runner's network traffic with the existing download and upload workflow. That checks the published revision and measures how much traffic the new path saves.

https://github.com/huggingface/huggingface_hub/releases/tag/v2.9.0
