Google Cloud's Cloud SQL for MySQL version policy lists January 1, 2027, as the start of extended support for MySQL 8.0. Instances still on that major version will be enrolled automatically and keep running with an additional support charge. Upgrading to a major version in regular support, such as MySQL 8.4, ends that charge after the upgrade completes.

Google's pricing page lists region-specific rates. For dedicated-core instances, the surcharge is based on vCPU usage. For shared-core instances, it is charged per running instance. Read replicas are billed at the same extended support rate as standalone instances, so count them when estimating the cost of waiting for a maintenance window.

For the upgrade, run the Cloud SQL precheck and rehearse the move on a clone. Try connecting with the same application driver you use in production, using a newly created test account as well as an existing one. Google documents that new accounts created after an 8.0 to 8.4 upgrade default to caching_sha2_password. A successful test with an existing account alone can miss a connection problem that surfaces later when a service gets new credentials.

https://docs.cloud.google.com/sql/docs/mysql/db-versions
