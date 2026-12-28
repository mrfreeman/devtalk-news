LangChain released Deep Agents 0.7.58 on December 27. The project's GitHub release notes describe a change to agent startup. When an application creates an agent, the Python SDK no longer loads prompt-caching middleware for OpenAI, Amazon Bedrock and Fireworks up front. It loads the relevant middleware when the agent first calls a matching model. Anthropic already used this approach.

This can save startup work in a shared Python environment that has several provider packages installed. For instance, a short-lived worker that uses only an Anthropic model can avoid loading the OpenAI and AWS dependencies that the caching setup previously pulled in. The change concerns imports triggered by Deep Agents. Application code can still import those packages itself during startup. The release is available on PyPI.

To measure the effect, start a fresh process for each run and time agent construction separately from the first request. Use the same dependencies and model on both versions. If the application changes providers during a session, time the first request after a switch as well. That shows whether a particular import cost disappeared from the workflow or moved to the first call that needs it.

https://github.com/langchain-ai/deepagents/releases/tag/deepagents%3D%3D0.7.58
