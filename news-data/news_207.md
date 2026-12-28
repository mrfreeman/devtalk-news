VideoLAN released dav1d 1.6.0 on December 26. The CPU-based AV1 decoder now uses a mostly lock-free scheduler. In his release announcement, VideoLAN's Jean-Baptiste Kempf explained that the previous scheduler frequently woke workers that found an empty queue. The new scheduler wakes workers when there is work for them and removes a lock that was held per frame.

Kempf reported about 12% faster decoding at 32 threads and about 40% at 64 threads in the project's scheduler benchmark. The gain at four or eight threads was about 2% to 3%. The release also packs the intermediate data used during frame decoding more tightly. These benchmark results describe the decoder on the tested workload. A production pipeline that spends most of its time encoding may see a much smaller change in total job time.

For teams that decode AV1 in software, a useful upgrade test is to replay the same clips at the same CPU allocation with both versions. Compare aggregate frames per second and peak memory with one stream and with the number of simultaneous streams a worker normally handles. A thread count that helps a single stream can leave less CPU for neighboring jobs, so tune for throughput at production concurrency.

https://jbkempf.com/blog/2026/dav1d-1.6.0/
