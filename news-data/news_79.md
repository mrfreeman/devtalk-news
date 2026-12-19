OpenAI released GPT-Live-1.2 on December 18, adding native full-duplex video to its voice model. The same session can now listen to speech, produce audio and process a live camera or shared-screen stream at once. The model is available through the OpenAI API under the gpt-live-1.2 identifier.

For an existing Live API integration, the main transport change is to include video in the WebRTC offer and select gpt-live-1.2 when creating the session. OpenAI says a caller can start sharing a camera without restarting the conversation. That matters for support and onboarding flows because the agent can keep conversational context while the user changes from verbal explanation to visual evidence.

The release also adds speech_eagerness at session startup. A low value gives the caller more time to pause, a high value encourages quicker replies, and medium remains the default. This is not just a voice-style setting. Teams should tune it against interruption rate and task duration, since a fast support bot may feel efficient while the same behavior can be disruptive during troubleshooting or accessibility guidance.

When a Live session delegates work to the Responses API, developers can enable include_input_audio to send the latest caller audio together with the transcript. The practical benefit is preserving cues that transcription may lose, such as hesitation, pronunciation or background context. The cost and privacy consequence is that more raw media leaves the realtime session boundary, so retention rules and consent screens should be reviewed before enabling it.

The API receives ten additional built-in voices across Turkish, Mandarin Chinese, Spanish from Spain, Korean, Egyptian Arabic and Indian English. OpenAI reports 40 API voices in total. Voice availability is broader than before, but language support should not be treated as proof that every accent, name or domain term is reliable. Teams still need evaluation sets based on their actual callers.

The clearest engineering use cases are visual customer support, guided hardware setup, field-service assistance and in-app onboarding through screen sharing. A voice-only agent can ask what an error looks like; a video-capable agent can observe the state and respond while the user continues working. That can remove several upload and confirmation steps from a workflow.

There is also a new failure surface. Video introduces camera permissions, variable uplink bandwidth, frame timing, device heat and sensitive information that may appear outside the intended subject. A production design should expose an obvious camera state, stop capture immediately when the user disables it, avoid recording by default, and degrade to audio when the stream becomes unstable. These are engineering recommendations, not new requirements announced by OpenAI.

OpenAI says GPT-Live-1.2 scored higher than or tied the other evaluated models on four of five video benchmarks and led four of five voice benchmarks. Those are vendor-reported results. The release page also warns that the model can miss quick movements, misread small text or claim that a user completed a step that was skipped. Any workflow that changes an account, device or financial state should therefore require explicit confirmation instead of treating visual observation as authoritative.

A sensible rollout starts with recorded test scenarios, then a small opt-in cohort. Measure time to resolution, interruption frequency, video dropouts, incorrect visual claims and the rate at which an agent asks for confirmation. Keep a voice-only fallback and log state transitions rather than raw media wherever possible.

OpenAI confirms API availability but does not publish new pricing figures or workload limits on the release page. Before capacity planning, teams should verify the current project access, rate limits and media pricing in the API documentation and dashboard rather than extrapolating from older Live models.

https://openai.com/index/introducing-gpt-live-1-2/
