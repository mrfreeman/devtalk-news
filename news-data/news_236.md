Nous Research published Hermes Agent 1.1.2 on GitHub on December 28. The release notes describe a trial in which the agent can suggest a schedule after completing a task it judges worth repeating. The suggestion appears as a card in the chat. The agent saves the job only after the user approves it. The card appears at most once per chat and goes away when the user types another message.

The trial is limited to half of new installs that share usage metrics. Existing installs and messaging apps are outside the trial. The patch itself is available for desktop, the command line, Docker and Hermes Cloud. Updating an existing installation gets the patch without enrolling it in the experiment.

A useful first test for an eligible installation is a weekly digest of releases from one repository. Before approving the schedule, check that the proposed job names the repository and keeps the intended date range. Then compare its first scheduled result with a manual run. A one-off digest can rely on shorthand from the chat, while a recurring job needs enough detail to produce the intended result each time.

https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2
