DigitalOcean says its Droplet snapshot billing will change on January 1, 2027. From that date, each copy stored in an additional region will be billed at the same rate as the original, including copies created before January 1. The notice covers Droplet snapshots, which are images of virtual machine disks. Volume snapshots cannot be copied between regions.

At DigitalOcean's published rate of 0.06 USD per GB per month, a 100 GB snapshot kept for a full month in its original region and two additional regions would cost 18 USD per month, up from 6 USD. That example assumes each copy has the same billable size. Keeping a month of older snapshots in several regions can add up even when the team creates no new copies.

For a team that uses snapshots for disaster recovery, the useful inventory is the snapshot and its list of regions. DigitalOcean shows that list in the control panel and exposes it through the API. Compare the inventory with the recovery runbook and test that you can boot a replacement Droplet in the region the runbook calls for. That gives you a basis for deciding which copies to keep when the charges start.

https://docs.digitalocean.com/release-notes/upcoming/droplet-snapshot-regional-copy-pricing/
