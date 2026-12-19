The OpenSearch Project published new vector-search performance results on December 17, separating improvements that are already available in OpenSearch 3.9 from an Intel SVS engine that remains experimental. That distinction is important for teams deciding what they can deploy now and what belongs in a laboratory evaluation.

The production-ready part starts with native SIMD scoring for cosine similarity. In OpenSearch 3.9 and later, memory-optimized search can use AVX-512 instructions directly when comparing FP16 vectors on supported processors. In the project’s test, average throughput rose from about 300 to 330 queries per second, an increase of roughly 10 percent. Median latency fell by about 8 percent and the 99th percentile improved by about 11 percent.

Those numbers do not apply to every vector workload. The accelerated path depends on the processor instruction set, vector representation, distance metric and index configuration. A cluster on older hardware, or one that does not store FP16 vectors, should not expect the same gain merely from upgrading OpenSearch.

OpenSearch 3.9 also adds BF16 scalar quantization to the Faiss engine. FP16 and BF16 both use two bytes per dimension, which cuts vector storage in half compared with FP32. The formats allocate their bits differently. FP16 keeps more precision but has a narrower numeric range. BF16 preserves the exponent range of FP32, avoiding clipping for embeddings with very large or very small values, but provides fewer mantissa bits and can reduce recall.

On recent Intel processors with AVX-512 BF16 support, OpenSearch can calculate BF16 inner products with native instructions. Systems that have baseline AVX-512 but lack the BF16 extension convert values to FP32 for computation. The practical choice is therefore not simply smaller versus faster. Teams need to measure recall, latency and throughput on their own embeddings and on the exact processor generation used in production.

The more dramatic benchmark concerns Intel Scalable Vector Search, or SVS. OpenSearch integrated SVS as the first tenant in a new k-NN sandbox for experimental engines. SVS combines a single-layer Vamana graph with vector compression. Its LeanVec mode reduces dimensions before applying locally adaptive quantization, which lowers the amount of data read while traversing the graph.

At matched recall on three datasets containing 5 million to 10 million vectors, the project reports 1.5 to 2.6 times the query throughput of a Faiss HNSW index that stored FP16 vectors. Graph memory was 37 to 40 percent lower. Median latency improved by 38 to 69 percent. Tail latency was not uniformly better: the 99th percentile improved on two datasets but was effectively unchanged on the third.

The benchmark controlled recall at approximately 0.95 and used two Intel-based data nodes, each with 16 virtual CPUs and 128 GiB of memory. That makes the comparison more useful than an unmatched speed test, but it is still evidence from three selected datasets and one infrastructure profile. Different embedding distributions, dimensions, shard layouts and concurrency levels can change the result.

SVS is not part of any released OpenSearch distribution. The published results came from a k-NN plugin built from the OpenSearch 3.9 release tag with sandbox support enabled and run against a snapshot build of OpenSearch core. Teams must build the plugin from source to try it. The LVQ and LeanVec compression modes require Intel CPUs, although the Vamana graph with flat or scalar-quantized encoders is not limited to Intel hardware.

That availability boundary should shape adoption. The native FP16 cosine path and BF16 encoder can be assessed during a normal OpenSearch 3.9 or later upgrade. SVS should be isolated in a disposable benchmark cluster, not introduced into a production domain on the strength of headline numbers. Sandbox engines are reviewed and exercised in continuous integration, but they are excluded from the default build precisely because they are not yet production-ready.

A useful evaluation begins with a fixed ground-truth set and a recall target. Build identical datasets with the current HNSW configuration and one candidate encoding, warm both indexes, then compare sustained throughput and median and tail latency under the same concurrency. Include graph memory, index size, build time and merge pressure, because a faster query path can still be a poor operational trade if indexing becomes too expensive.

Teams using FP16 cosine search on compatible Intel hardware have the lowest-risk opportunity. They can upgrade a replica or test cluster, confirm that the optimized kernel is active and compare real query traces. The expected improvement is incremental rather than transformational, so an unexplained multi-fold speedup or regression should trigger a configuration review.

BF16 deserves a data-quality gate. Before changing the encoder, inspect the range and outliers of the stored embeddings. Measure recall at the same candidate count and search depth, then tune query parameters only after the baseline is recorded. Wider numeric range can prevent FP16 clipping, but reduced precision may matter more for a dataset whose nearest neighbors are separated by very small score differences.

For SVS, reproduce the project’s discipline rather than its exact settings. Calibrate both engines to the same recall, run more than one pass and keep the hardware fixed. The project found that suitable search-window values varied substantially across its three datasets, so copying one parameter set would make the comparison misleading.

The OpenSearch Project Blog is the primary source for the implementation details, benchmark setup and availability limits. The practical conclusion is two-tiered: OpenSearch 3.9 users can test the existing AVX-512 and BF16 paths now, while Intel SVS is a promising source-built experiment that still needs production packaging, compatibility evidence and workload-specific validation.

https://opensearch.org/blog/faster-vector-search-in-opensearch-avx-512-optimizations-and-the-intel-svs-engine/
