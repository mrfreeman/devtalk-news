Anthropic launched Resumable Messages in beta on December 22, according to the Claude Platform release notes. The Messages API can return a continuation token when a response reaches its output limit, hits the server timeout or pauses during server-side tool work. Clients opt in with the resumption-2026-10-08 beta header. On the Claude API, Claude Opus 4.8 and Claude 5 or later support resuming incomplete blocks. Older models can pause only directly after a server tool call or result.

For a request outside a message thread, send back the completed blocks as assistant content along with the latest token. The API replays an unfinished block from its beginning. Anthropic says a regular token expires 24 hours after the response that issued it and is limited to the organization and workspace that received it. A streaming client still needs an error path for a connection that drops before the token arrives.

Suppose a web app streams a release checklist. In staging, use a long enough response to trigger a pause partway through a paragraph. When the client resumes, build the response block from all its deltas. In the UI, skip replayed text only if that text was already displayed. Check that the saved checklist and the visible version both contain the paragraph exactly once, including after a page reload.

Set a limit for the full assistant turn. Anthropic bills each request and counts earlier output the model sees as input on continuation. Track usage across calls and cap the number of continuations, so a single long report cannot consume the budget for the rest of the queue.

https://platform.claude.com/docs/en/build-with-claude/resumption
