Redis Software stopped providing fixes for databases running Redis 8.4 on January 1, 2027, according to the Redis Software product lifecycle and release notes. The database and the cluster that hosts it have separate support schedules, so a supported cluster can still contain an out-of-support database.

The compatibility table lists Redis 8.6 on Redis Software 8.0.18 and 8.0.20, along with newer 8.2 releases. Redis Software 8.0.16 bundles 8.4 but lacks 8.6. On that cluster version, moving a database to 8.6 means upgrading the cluster first and the database second.

Inventory both versions before scheduling work. If the application uses Redis Streams as a queue, try the upgrade on a staging database with the production client settings. Leave some messages pending before the upgrade, then check whether workers reconnect, reclaim the pending entries and acknowledge new messages. Measuring those steps gives you a better sense of the interruption users might see than checking whether the database responds to a ping.

https://redis.io/docs/latest/operate/rs/installing-upgrading/product-lifecycle/
