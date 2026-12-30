Microsoft released PowerToys 0.103.3622 on December 29 with fixes for Mouse Without Borders, the utility for sharing a mouse, keyboard and clipboard between Windows PCs. According to the PowerToys release notes on GitHub, service mode now recognizes the LocalSystem account by its Windows security identifier. The previous check depended on an English name and could fail on a localized installation.

The hotfix also changes how Mouse Without Borders checks the path of a process at the other end of a named pipe. It resolves the final path when a PowerToys or user profile directory is reached through an NTFS junction or symbolic link. That fixes failures in clipboard sharing and communication with the Settings app in those setups. Microsoft provides x64 and Arm64 installers for both per-user and machine-wide installs.

For teams that manage Windows desktop software, these fixes suggest two separate regression checks. On a non-English Windows image, restart the utility in service mode and check that input still reaches the paired machine. On an image with a junction in the profile path, test clipboard transfer and a settings change as well. A successful service launch alone would miss the failure that affects the second setup.

https://github.com/microsoft/PowerToys/releases/tag/v0.103.3622
