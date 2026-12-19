The Go project published new post-quantum migration guidance on December 17 and recommends moving production builds to Go 1.27.5 or Go 1.26.12, both released on December 8. The update is not only a policy statement. It changes how the toolchain verifies downloaded modules and how TLS clients choose key exchanges.

From these versions, the go command verifies the Go Checksum Database transparency log with both its existing Ed25519 signature and a new ML-DSA-44 signature. That matters for build pipelines because the checksum database is part of the trust path used when new dependency versions add go.sum entries. Older toolchains still work today, but they do not perform this dual verification.

TLS behavior also changes. Go clients using TLS 1.3 now send X25519MLKEM768 and P-384 key shares by default, while P-384 and P-521 move ahead of X25519 and P-256 in preference order. The Go team says applications can restore the earlier ordering with the tlsdemote256ecc setting, but that should be treated as a measured compatibility exception rather than a routine rollback.

The operational trade-off is real. Go's tests measured 26% to 33% more client CPU per handshake against a post-quantum-capable server, 110% to 147% more against other TLS 1.3 servers, and 129% to 175% more against TLS 1.2 servers. These figures describe handshake CPU, not total application CPU, so the effect will vary sharply between long-lived connections and services that create many short connections.

Two configuration details can silently reduce the intended protection. A go.mod language version older than Go 1.24 may disable post-quantum key exchange, and an application that sets tls.Config.CurvePreferences can override the new defaults. Teams should inventory both before assuming that a toolchain upgrade changed every deployed connection.

A safe rollout starts in CI. Update the toolchain image, regenerate a clean dependency cache, and confirm that module downloads and checksum verification succeed. Then benchmark handshake rate, latency and CPU against the actual mix of TLS 1.2, TLS 1.3 and post-quantum peers. Pay particular attention to API gateways, proxies, service meshes and clients that disable connection reuse.

Compatibility testing should include legacy endpoints and middleboxes. A peer that supports neither of the initially offered key shares can add a round trip, while custom curve lists may fail under stricter policies. The new tlskex settings can require post-quantum exchange or disable standalone X25519 and P-256, but enabling them globally before measuring partner support can turn a security migration into an outage.

Private PKI users have additional options. Go 1.27 supports ML-DSA certificates, and new TLS authentication settings can reject 256-bit elliptic curves or require ML-DSA across the verified chain. Public WebPKI users cannot make the same switch yet, so the practical near-term work is to upgrade the runtime, preserve interoperability evidence and prepare certificate inventories for later changes.

For regulated builds, the releases also include Go Cryptographic Module v1.26.0, the first validated module version with ML-DSA. Projects that set GOFIPS140 should select v1.26.0 explicitly if they need those capabilities, because the certified alias will continue to select the older module until Go 1.28.

The engineering conclusion is narrower than replacing every classical algorithm immediately. Upgrade supported toolchains first, remove accidental configuration overrides, measure handshake-heavy paths and introduce stricter policy one service boundary at a time. That provides verifiable progress without hiding the performance and compatibility costs.

https://go.dev/blog/go-256ecc-pqc
