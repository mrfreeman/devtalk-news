ScyllaDB has narrowed maintenance of its Java Driver 3.x as of January 1, 2027. The company's release notice says the branch will receive patch releases for critical bugs and security issues until it reaches end of life in the second quarter of 2027. New minor releases and merges from the upstream Apache Cassandra Java Driver have ended. ScyllaDB directs teams doing active development to its 4.x driver.

One setting to check during migration is request consistency. In 3.13.0.1, the 3.x driver changed its defaults from LOCAL_ONE to LOCAL_QUORUM for ordinary requests and from SERIAL to LOCAL_SERIAL for the serial phase of lightweight transactions. ScyllaDB says the 4.19.4.1 release made the same changes. A move to 4.x also requires application changes because the two major versions are binary incompatible.

Before changing the dependency, record the effective consistency levels for ordinary requests and conditional writes in the current service. For example, if writers in two datacenters use a conditional insert to reserve the same identifier, test that path with the intended serial consistency set explicitly. Start with the same settings on both driver versions so you can attribute changes in behavior to the driver migration before testing a separate consistency change.

https://forum.scylladb.com/t/release-scylladb-java-driver-3-13-0-1-3-x-freezes-on-1-january-2027/12867
