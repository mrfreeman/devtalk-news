Mike C. Fletcher announced PyDispatcher 3.0.0a3 on the VRPlumber blog on December 29. The prerelease is available on PyPI. PyDispatcher routes signals between objects inside a Python process. The 3.0 series raises the minimum Python version to 3.9, and the latest alpha includes fixes for callbacks with positional-only or keyword-only arguments.

The release adds a tap for observers that just need to know which signal fired and who sent it. A tap runs after connected receivers on ordinary or robust sends. It gets no payload, and the dispatcher leaves its return value out of the response list. That lets it skip the argument matching used for ordinary receivers. The exact-match send method skips taps entirely.

A useful compatibility test is to run an event-heavy workload with a tap that counts signals by name, leaving payload-dependent callbacks on their existing subscriptions. Compare those counts with the events the workload emits, paying particular attention to calls that use exact-match dispatch. This can reveal gaps in monitoring before you use the alpha to replace a catch-all listener.

https://blog.vrplumber.com/b/2026/12/29/pydispatcher-300a3-released/
