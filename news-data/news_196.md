Langfuse released version 4.106.0 on December 27. The project's GitHub release notes describe a change to the filters used by dashboards, widgets and the Tracing view. Fields such as Session ID, Trace Tags and Model now use the same labels across those screens. Existing saved dashboards and links continue to work.

The release also changes how two searches behave. In Tracing, Status now filters the observation level. Use the status message field to search the message itself. In widgets based on observations, a name search now matches any name containing the entered text. An exact match is still available.

That difference can matter when a team compares two agent steps with similar names. A widget filtered for retrieval can include retrieval retry when the broader match is used. When checking a dashboard after an upgrade, compare its observation count with a Tracing search over the same time range. Use an exact name match if the widget is meant to track just one step.

https://github.com/langfuse/langfuse/releases/tag/v4.106.0
