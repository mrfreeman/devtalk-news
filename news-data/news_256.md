ClickHouse published the source code for WalListener under Apache 2.0 on December 28. Its engineering blog describes a Postgres setup with one full standby and one Rust receiver. The primary can finish a synchronous commit once either has flushed the write-ahead log to disk. The receiver stores the log, while the full standby can replay it and take over as primary. The repository documents how to build and run the receiver independently of ClickHouse Cloud.

The receiver can archive log segments itself if the primary's archiver falls behind. If the receiver exceeds its configured disk budget, it keeps accepting log data but stops sending acknowledgments until it has archived and removed enough local data. A healthy synchronous standby can still acknowledge writes during that interval. If the listener is the only member able to acknowledge, that same backlog can leave commits waiting.

For a staging evaluation, interrupt access to the archive and track disk use, the receiver's last acknowledged log position and application commit latency. Run the exercise once with the standby healthy and once with it unavailable, then measure how quickly writes recover when archive access returns. This shows whether the configured disk budget can cover the outage your team plans for.

https://clickhouse.com/blog/inside-wallistener-open-source-technical-deep-dive
