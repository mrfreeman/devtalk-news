Apache Beam lists 2.79.0 as its December 23 release. The project's GitHub release notes introduce an experimental beam command in the Python SDK. The run subcommand executes a Beam YAML pipeline and passes runner options through to Beam. The pipe subcommand builds a two-step pipeline for reading and writing files, with CSV, JSON, Parquet and Avro as supported formats.

Add --dry-run to beam pipe to print the generated YAML without running the conversion. The output path passed to the converter is a file prefix. A downstream job should read the resulting shards by prefix and should expect a fresh output location for each run.

For example, a team moving daily customer exports from CSV to Parquet can generate the YAML with --dry-run and keep it in version control. Test a small fixture containing leading-zero identifiers, blank fields and timestamps before processing a full export. Compare the output schema and a few representative values as well as the row count. A conversion can preserve the row count while changing a field in a way that breaks a downstream join.

If a scheduler runs the command, pin the SDK version and check the exit code. The CLI distinguishes a failed pipeline, invalid arguments, missing packages and an interrupted run. That lets the job report a configuration problem separately from a pipeline failure with the same input.

https://github.com/apache/beam/releases/tag/v2.79.0
