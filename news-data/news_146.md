Databricks listed persistent streams for Zerobus Ingest in beta on December 23. The Databricks documentation explains how a producer can reconnect to the same stream and discover the last submission that reached durable storage. An offset identifies one submission, whether it contains a single record or a batch.

The producer must save the stream ID before sending data and retain enough information to map offsets back to the original records. After a restart it should replay only submissions after the durable offset reported by Zerobus. Sending the same record under a new offset can still create duplicate rows. The beta requires gRPC and a compatible Python, Rust, Java or Go SDK. Workspace admins can enable the preview where needed.

A recovery test can send numbered events to a scratch table, interrupt the producer with writes in flight, then restart it with the saved stream ID. Once the rows become visible, check that each event ID appears once and that there are no gaps. Include batches if the producer uses them. The test should verify that the application can reconstruct the records in each batch from its saved progress.

https://docs.databricks.com/aws/en/ingestion/zerobus-persistent-streams
