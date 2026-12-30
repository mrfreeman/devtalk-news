Cloudflare released version 0.13.1 of its AI Chat package on December 30. The GitHub release notes describe a fix for AIChatAgent, which converts older AI SDK v4 messages when it loads them. An assistant reply can contain text as well as a tool call or reasoning. Earlier conversions could drop that text. The new converter keeps it and preserves attachments and annotations on the stored message for the application to read.

Older transcripts that include v4 data messages need AI SDK 6.0.221 or later in the 6.x series, or 7.0.7 or later in the 7.x series. Earlier versions in those series can pass an empty assistant message to the model for each legacy data message. Content discarded by a previous conversion can only be recovered from a copy that still contains it.

Before upgrading an app with long-lived chats, take a staging copy of a thread containing an assistant reply with text and a tool call, plus a user message with an attachment. Open it in the app and send a follow-up that depends on the earlier reply. Check both the rendered transcript and the messages sent by the server to the model. The two checks cover different behavior because legacy attachments and annotations stay available to the app without being sent to the model.

https://github.com/cloudflare/agents/releases/tag/@cloudflare%2Fai-chat@0.13.1
