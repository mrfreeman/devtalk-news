Zep released Graphiti MCP Server 2.0.0 on December 27 with Graphiti Core 1.0.1. According to the project’s GitHub release notes, the server now requires clients to specify which group to use on every call that reads or changes graph data. A client that previously relied on the default main group can keep using its existing data by sending main as the group ID when writing and as an entry in the group list when searching. The server rejects calls that omit the group.

The server supports HTTP and standard input and output. Clients configured for the legacy SSE transport need to switch. Running from source requires Python 3.11 or later. Zep published two Linux container variants for x86-64 and Arm64, one that bundles FalkorDB and one that connects to an external FalkorDB or Neo4j instance. The migration guide calls out extra steps for older FalkorDB deployments that used a custom graph.

For an integration that serves multiple workspaces, update the application code that constructs tool calls and derive the group from the active workspace. On a staging copy, store two distinct test facts in two groups and verify that each workspace can still retrieve its own fact after the upgrade. Check that the existing records are discoverable before sending new traffic to the upgraded server.

https://github.com/getzep/graphiti/releases/tag/mcp-v2.0.0
