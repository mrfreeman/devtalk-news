LiveKit published Agents 1.9.8 and the matching AWS plugin to PyPI on December 31. The LiveKit release notes say the plugin removes Amazon Nova Sonic 1 and changes the default for new realtime sessions from Nova 2 Sonic to Nova 2.5 Sonic. Applications can still select Nova 2 Sonic explicitly.

There are two upgrade paths to check. A worker that uses the old Sonic 1 helper or reads the first-generation model ID from configuration needs a replacement before it can start a session. A worker that creates a realtime model without naming one can switch models even if its own code and configuration stay the same.

A useful first test is to upgrade the plugin while explicitly keeping Nova 2 Sonic in a staging worker that already uses it. Then run the same call on Nova 2.5 Sonic. Include a caller interrupting the agent mid-sentence and compare the time to the first audio response and how quickly playback stops. Testing the package change and the model change separately makes it easier to tell which one caused a regression.

https://github.com/livekit/agents/releases/tag/livekit-agents@1.9.8
