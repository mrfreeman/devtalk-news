Godot Engine published its first 4.9 development build on December 23. In this preview, a newly created project uses a dedicated rendering thread by default. Rendering one frame can overlap with scripts and physics for the next. Projects opened from an earlier version keep their existing settings, so developers can enable the option when they are ready to test it.

The Godot Engine release notes flag known threading issues, including the possibility of freezes or uneven frame delivery. The build is available for early testing. Desktop downloads include both standard and .NET editions for Linux, macOS and Windows.

To decide whether to opt in on an existing game, export the project twice with only the threading setting changed. Test a scene where scripts or physics already take up much of the frame budget, then repeat on a GPU-heavy scene. Compare slow frames as well as the average. A gain in the first scene tells you where the overlap helps, while new spikes or freezes can outweigh a higher average frame rate.

https://godotengine.org/article/dev-snapshot-godot-4-9-dev-1/
