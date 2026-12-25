Materialize Self-Managed 26.56.0 fixes a timestamp conversion error in its SQL Server connector. The Materialize release notes date the self-managed rollout to December 23, and the GitHub tag was published December 24. Affected datetimeoffset values could be shifted by the offset carried in the original value, placing events at the wrong instant in Materialize.

The release notes say existing tables must be recreated to get the fix. For a table populated from a SQL Server source, recreation means taking a new snapshot from upstream. Plan for that initial sync when choosing a window for the change, particularly if dashboards or downstream jobs read from the table throughout the day.

A useful validation is to compare records by primary key against their UTC instants in SQL Server. Include rows with zero, positive and negative offsets, as well as events close to midnight. Once the new snapshot is ready, check that a row with an offset and another representation of the same instant land in the same time bucket. Row counts alone would miss the timestamp shift.

https://materialize.com/docs/releases/
