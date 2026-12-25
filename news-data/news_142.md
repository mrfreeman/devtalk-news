Ollama released version 0.40.26 on December 24. The GitHub release notes list a change to the OpenAI-compatible Responses API. Ollama now builds each streamed text or reasoning item in a buffer. Previously, adding another chunk could copy the text accumulated so far. The savings grow when the response arrives in many small pieces.

In a benchmark attached to the change, processing a 64 KiB response through the API writer dropped from about 81 to 39 milliseconds. The test included JSON encoding and server-sent event formatting and used an in-memory HTTP recorder. It measured work on the server after generation, so those timings do not predict how quickly a model will finish responding over a network.

For a service that streams long answers, compare the two Ollama versions with the same model, prompt and hardware. Measure time to first event separately from time to completion. Use a response that mixes reasoning with visible text and check that concatenating the visible text chunks yields the same text as that stream's completed response. This catches assembly errors that a latency chart would miss.

https://github.com/ollama/ollama/releases/tag/v0.40.26
