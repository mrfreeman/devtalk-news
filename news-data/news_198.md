Vercel announced the public beta of Auto Routing for AI Gateway on December 26. Applications can send text requests to the model ID vercel/auto. The gateway rates request difficulty and ranks eligible models by capability and estimated cost. Team restrictions and context limits can rule out candidates before ranking.

In the Vercel changelog, the company explains that a session with a warm prompt cache usually stays with the same model and provider. A harder request can justify moving up to a more capable model. Tool results stay with the current model and provider during the tool loop, and a later user turn can be routed to a cheaper model after the cache expires.

The beta supports AI SDK 6 and later, OpenAI's Chat Completions and Responses APIs, and Anthropic's Messages API. Vercel bills the model that answers and, when it runs, the separate difficulty rating call. The actual model and provider are visible in response metadata or gateway logs.

For an engineering team testing the beta, replay complete sessions against the model it uses today. A support assistant might receive a long policy document on the first turn and answer several short follow-ups from the same context. Compare answer quality, total billed cost per completed session and time to first token on those follow-ups. A benchmark made up of isolated prompts would miss the cache reuse that could change the result.

https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway
