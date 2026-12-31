Amazon Web Services announced on December 29 that RDS Blue/Green Deployments can encrypt the green environment with a different AWS Key Management Service key. A team can use the feature to enable storage encryption on an unencrypted database or move an encrypted database to another key. RDS replicates changes from the production database to the green environment while the team prepares for the switchover.

AWS lists Aurora MySQL, Aurora PostgreSQL, and RDS for MySQL, PostgreSQL, and MariaDB as supported across all AWS Regions. The database still needs to run an engine version that supports blue-green deployments. The target key has to be enabled, and the identity creating the deployment needs permission to use it.

The interruption is concentrated at cutover. The RDS user guide says that the service pauses writes and drops existing database connections during switchover. It then moves the production endpoint names to the green environment. An application can keep its connection string, but its pool still needs to discard broken connections and reconnect.

For example, a team moving an RDS PostgreSQL database to a customer-managed key can rehearse the cutover with a staging copy under normal write load. Measure how long it takes for new writes to succeed again, and check what the application does when it loses the connection before receiving a commit confirmation. Retrying that operation blindly can create duplicate work. A request identifier that the application records with the write gives it a way to check the outcome before retrying.

https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-blue-green-encryption-changes/
