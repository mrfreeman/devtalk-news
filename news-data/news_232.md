Homebrew released 7.0.23 on December 28. According to the project's GitHub release notes, the installer now preserves the unlinked state of a formula that is already installed when another package upgrades it as a dependency. An unlinked formula is still on disk, but its usual links into Homebrew's prefix have been removed. The old behavior could bring those links back during a dependency upgrade and displace the version a developer had chosen to link.

The release also fixes a related problem for unlinked and keg-only formulae. If a developer installed one by name, a later dependency upgrade could lose the record that it was explicitly requested. Homebrew could then remove it as an unused dependency after the package that depended on it was removed. The installer now preserves that record.

If your development machine has multiple versions of a runtime, check both the executable path and the reported version after upgrading a package that depends on it. For PHP, for example, the path tells you which executable your shell resolves and the version tells you what actually runs. An upgrade log on its own only tells you what Homebrew installed.

https://github.com/Homebrew/brew/releases/tag/7.0.23
