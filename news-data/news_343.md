The Foxglove MCAP release notes for January 2 list a timestamp fix in mcap-ros1-support 0.9.2, the Python package for ROS 1 recordings in MCAP files. The reader previously converted datetime filters through floating-point seconds. Rounding could shift the start of a requested window by a fraction of a microsecond and cause the reader to skip a message logged exactly at that boundary.

The release also fixes a separate problem for batch readers that share one decoder factory. Schema IDs belong to individual MCAP files, so the same ID in two recordings can refer to different message definitions. The updated decoder checks the schema name and definition before reusing its cached decoder. Foxglove also lists a security fix for decoding untrusted ROS 1 schemas.

If a replay job divides a recording into consecutive windows, put a test message exactly at a split point and compare the combined output with a single pass through the file. Give each fixture message a distinct payload and check the values as well as the count. Otherwise a duplicate at the join could mask a missing message.

https://github.com/foxglove/mcap/releases/tag/releases%2Fpython%2Fmcap-ros1-support%2Fv0.9.2
