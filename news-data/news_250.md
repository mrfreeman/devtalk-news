n8n published 2.50.21 on December 29. The project's GitHub release notes describe a backport that lets workflow history cleanup remove redundant versions saved through the Model Context Protocol, or MCP. Each MCP save previously received a name that made it look like a version someone wanted to keep. A database migration now marks existing untouched MCP versions so daily compaction can remove redundant saves.

The linked implementation notes say compaction preserves current, published and in-review versions. They also describe an upgrade edge case. If an instance moves from this release to any version from 3.0 through 3.7, someone renames a flagged item there, and the instance later moves to 3.8 or newer, cleanup can still remove that renamed version.

Teams using workflow history as a rollback record can test the upgrade on a copy of their instance. Check an untouched MCP save, a version named by an operator and a published version after the next compaction run. For workflows that need a durable rollback point across upgrades, keep an exported copy in version control.

https://github.com/n8n-io/n8n/releases/tag/n8n@2.50.21
