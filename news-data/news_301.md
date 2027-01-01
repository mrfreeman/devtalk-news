Railway's Infrastructure as Code documentation names January 1, 2027 as the cutoff for its legacy deployment config files. For services already using Config as Code, Railway has read railway.toml or railway.json at deploy time and used those values in place of the matching dashboard settings. Railway says deployments will stop reading those files at the cutoff. The documentation gives a date without a time of day.

Compare the settings recorded on a previous deployment with the settings saved on the service. Suppose a database migration runs before startup because railway.toml defines a pre-deploy command. If the saved settings omit that command, the app may still start while the migration is skipped. Check the pre-deploy logs and startup command on a staging deployment before relying on the saved configuration in production.

Teams that keep deployment settings in Git can migrate to Railway's project-level Infrastructure as Code. The migration command can preview a TypeScript configuration before writing it. Generating the file leaves the service settings as they are. Railway documents clearing the legacy Config File path through its cutover step before running a plan for the affected service.

https://docs.railway.com/infrastructure-as-code
