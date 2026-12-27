Anomaly released Blood 0.0.25 on December 27 to address regressions from 0.0.24. According to the GitHub release notes, the compiler now reuses more type information during uncached checks. It also fixes a false ownership error for some temporary views created inside loops.

The maintainers list compiler downloads for Linux on x86-64 and Arm64, macOS on Apple silicon, and experimental Windows on x86-64. The patch introduces no new breaking changes from 0.0.24. Projects coming from 0.0.23 still need the earlier migration, and Blood remains in pre-alpha.

The performance fix matters most to jobs that start with an empty compiler cache. To see whether it helps your CI, compare the first compiler check on the same commit with each version using separate empty caches. Then compare a second run with each cache intact. That gives you separate numbers for a fresh runner and for the edit-and-check loop on a developer machine.

https://github.com/anomalyco/blood/releases/tag/v0.0.25
