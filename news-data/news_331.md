Branchkit 0.15.0 was released on January 1, the same day the project introduced its local PostgreSQL branching tool on the PostgreSQL website. The GitHub release notes say setup can now find a database from more environment variables, including separate host, port and database settings. It also reads PostgreSQL connection strings written as keyword and value pairs. A related fix carries host and login settings into the environment file of a new Git worktree.

Each worktree can point to a database copy on the same local PostgreSQL server. Branchkit clones from an idle snapshot so the application can stay connected to its original development database. The tool supports PostgreSQL 13 through 19 on macOS and Linux, including a PostgreSQL server running in Docker. It is designed for local development.

For a migration that renames a column, start the application from two worktrees seeded with test data. Before running the migration, have each instance report the database name from its active connection. Apply the migration in one worktree, then confirm that a read of the old column still works in the other. Checking the live connection catches cases where the application's environment loader chooses different settings from those the CLI wrote.

https://github.com/jvandenaardweg/branchkit/releases/tag/v0.15.0
