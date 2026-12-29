Netlify added two ways to send instructions to Agent Runners while a task is running on December 28. According to the Netlify changelog, a steering message can interrupt the current step and let the agent continue the same task with the work it has already done. A queued prompt starts a separate task afterward. This is available in the new Netlify experience once a project's first run is over.

Each run can hold up to three queued prompts. They start in the order they were added, even if the dashboard tab is closed. Netlify Docs says the queue pauses if a task fails or the user stops it. A team that has reached its concurrent run limit or used up its credits can also see a follow-up wait to start.

If a runner is building a search form against the wrong endpoint, send the correction while the work is in progress. For a separate task such as adding keyboard navigation tests, a follow-up can save a round trip to the dashboard. If that follow-up depends on a design decision you still need to review, wait to submit it. The queue advances when the previous task finishes, before you have necessarily reviewed its preview.

https://www.netlify.com/changelog/2026-12-28-agent-runners-steer-and-queue-prompts/
