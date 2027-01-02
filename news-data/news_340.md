HexaCluster announced the first public release of pg_ebr in a January 1 post on PostgreSQL.org. Version 1.0.0 brings Oracle's Edition-Based Redefinition to PostgreSQL 18 and 19. Each database session selects an edition, so two versions of an application can call a function by the same name and get the implementation intended for that release. Views and triggers can also vary by edition while both versions write to the same tables.

That makes it possible to stage a database API change while the old application is still serving requests. Edition-specific views can expose different columns, and triggers can synchronize the old and new representations during the transition. The extension requires superuser access to install and a server that can load custom C extensions. Oracle packages and synonyms are outside its scope.

For a rollout rehearsal, start two application instances with separate connection pools and point each pool at its intended edition. If the new release splits a customer name into two fields, write a record through each version and read it back through both. Then recycle the connections and rerun the checks. That gives you a way to catch both a missing conversion and a pool that reconnects with the wrong edition before you switch traffic.

https://www.postgresql.org/about/news/pg_ebr-v10-has-been-released-3510/
