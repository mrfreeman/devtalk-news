The MariaDB Foundation published the 13.3.0 preview on December 23. Its release announcement lists JSON as a distinct column type. In previous versions, a column declared as JSON used an alias for LONGTEXT. The preview also adds multi-valued indexes for JSON arrays, which can help queries that search for elements inside an array. This build is available for testing, and the feature set can still change before a stable release.

For applications that generate models from a database schema, the change is worth testing at the driver boundary. The MariaDB issue for the feature describes an ORM that expected a decoded array or object and received a string when it inferred the type from column metadata. The preview changes the server type, and the behavior an application sees also depends on how its driver and ORM interpret it.

Use a disposable database to create the same events table on your current version and the preview. Insert a JSON object with an array, a JSON null and a SQL NULL. Read each through the application's normal data layer and compare both the values and the types it returns. If the application often searches the array, check the query plan with realistic data before making the new index part of a migration.

https://mariadb.org/%F0%9F%8E%84mariadb-13-3-christmas-preview/
