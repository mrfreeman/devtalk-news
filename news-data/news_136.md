OpenAI released version 0.30.0 of its Python Agents SDK on December 24. The GitHub release notes introduce a configuration option for the input checks that run at the start of an agent workflow. The package is available on PyPI as openai-agents.

The new input_guardrail_input_format option in RunConfig lets an application pick the same representation for prepared strings in both streaming and non-streaming runs. Set it to preserve to pass a string through, or use input_items to wrap the string as a user message in a list. Leaving the option unset keeps the existing behavior for each run mode. Input already prepared as a list, including input combined with session history, stays a list. The option affects initial guardrails configured on the agent or the run. Handoff and resume checks are outside its scope.

For an application that streams chat replies and runs batch jobs, test the same input validation rule in both entry points. Use a short text request, a list of messages and a request with session history. Assert that the callbacks receive the expected shape and reach the same decision for equivalent requests. This gives teams a regression test for the format their guardrails depend on.

https://github.com/openai/openai-agents-python/releases/tag/v0.30.0
