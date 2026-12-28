Cherri 3.0.1, released on December 28, changes how the open source compiler for Apple Shortcuts handles signing. In the GitHub release notes, the Cherri project says builds now upload a shortcut to a remote signer only when the caller selects one. Existing scripts that pass the old HubSign flag need to switch to the new signing server option. The release adds Shortcuty alongside HubSign and custom servers. Remote services sign shortcuts for sharing with anyone, while local macOS signing supports a contacts-only mode.

The release also fixes unsigned builds that ignored the requested output path. For Go users, the module now has a version 3 suffix, so installs targeting that path can resolve v3 releases. The previous unsuffixed path was stuck on 1.3.2 when installing the latest version.

For a team building shortcuts in CI, a useful upgrade test is to compile an unsigned artifact on Linux and verify that it lands at the path the release job expects. Run signing as a separate step on a Mac for internal distribution, or select an approved service explicitly for public releases. Keeping the steps separate lets reviewers inspect the generated artifact before it goes to an external service.

https://github.com/electrikmilk/cherri/releases/tag/v3.0.1
