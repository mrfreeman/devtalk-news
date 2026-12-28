Hugo released version 0.173.2 on December 27. According to the project's GitHub release notes, the static site generator now produces consistent search index output when a site indexes multiple custom fields. Earlier builds could process those fields in a different order each time, shifting token positions and changing the hashes of index chunks even when the pages were identical.

Hugo adds content hashes to search chunk filenames in production builds. If those names change on every build, deployment tools can treat the chunks as new files and visitors can miss a cache hit on the old URLs. The patch also fixes a search behavior site owners can see directly. A quoted phrase now stays within a field, so words at the end of a title and the start of a description do not form an exact match together. Hugo still labels built-in search experimental.

For a documentation site that indexes product and component names as custom fields, build the same revision twice in clean output directories with the production configuration. Compare the search chunk names and checksums, then run a small query test with one phrase that appears intact and another that straddles the title and description. That checks both repeatable deploys and the results readers actually get.

https://github.com/gohugoio/hugo/releases/tag/v0.173.2
