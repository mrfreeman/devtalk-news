Prisma published the first stable release of Prisma ORM 8 on December 22 under the tag v8.0.1. The project's GitHub release notes list PostgreSQL as generally available. The MongoDB, MySQL, MariaDB and SQLite packages are still in Early Access, so teams using those databases need to assess the maturity of their connector before upgrading.

For an existing Prisma 7 project, check what the build installs before changing application code. Prisma's release status page says installing the prisma package without a version now gives you the version 8 CLI. That CLI drops commands such as prisma generate and prisma migrate dev. A team staying on version 7 can pin both the CLI and client to that major version and use the committed lockfile in CI. Prisma plans bug fixes and security updates for version 7 through June 22, 2028. Version 8 requires TypeScript 5.9 or later and supports Node.js 22 from 22.18, Node.js 24 from 24.11, and Node.js 26 or later.

The PostgreSQL upgrade guide separates moving queries from switching schema migration tools. Both clients can use the same database while Prisma 7 still owns migrations. Start with a read-only route, such as a paginated list of invoices, and compare the old and new results on the same fixtures. Include equal sort keys at a page boundary and rows with missing optional data. A successful build alone cannot show whether the two routes return the same rows in the same order.

Move schema migration ownership after the team is satisfied with the query changes. Rehearse that handoff on a staging copy and review the first migration plan for unexpected schema changes. Keeping the two steps separate lets the team revert a route without also reversing a schema migration.

https://github.com/prisma/orm/releases/tag/v8.0.1
