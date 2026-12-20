GitHub has added cryptography alerts to AI Scan for repositories. The public preview can flag selected uses of weak cryptography that may need replacement or safer configuration, and classical cryptography that teams should review while planning a post-quantum migration.

The GitHub Changelog announcement was published on December 18. The detections are available on GitHub.com and are enabled by default for repositories that already use AI Scan for repositories. They are not available on GitHub Enterprise Server.

The useful distinction is context. Searching a codebase for algorithm names can locate strings, imports and configuration values, but it does not show whether an occurrence protects a production connection, verifies a signature or exists only in a test. GitHub says each new alert points to the relevant code or configuration, explains why it was flagged and recommends what engineers should investigate or change.

This can turn a broad cryptography audit into a prioritised engineering backlog. A team might find the same algorithm name in a TLS configuration, a fixture that generates sample certificates and a compatibility test. Treating all three as equally urgent creates noise. A context-aware alert can help reviewers start with the use that protects real traffic, while keeping the final decision with a security engineer.

The preview covers two different problems that should not be mixed. Weak cryptography may require a near-term fix because its current configuration or primitive is unsafe. Classical cryptography marked for post-quantum review may still be acceptable today. That second alert is a migration signal, not proof of an exploitable vulnerability.

Findings appear in the existing code scanning backlog alongside CodeQL alerts. Teams can assign them, link them to issues, include them in security campaigns and use agentic autofix. AI Scan runs independently of CodeQL, although GitHub uses existing CodeQL alerts to suppress matching findings on a best-effort basis.

AI Scan for repositories examines the default branch and supports all programming languages. People with write access can start a scan on demand. Repository administrators and security managers can enable a weekly schedule, which is off by default. A merged fix does not automatically start another scan, so verification requires an on-demand run or the next scheduled run.

Availability depends on repository ownership and visibility. Organization-owned public repositories can use the feature without an active-committer licence. Private and internal organization repositories require GitHub Code Security or GitHub Advanced Security. Public repositories in a personal account are supported, while private repositories in a personal account are not. A GitHub Copilot licence is not required.

Cost is an important operational limit. Every scan consumes Code Security AI credits and GitHub Actions minutes. GitHub also limits a repository scan to 30 minutes and 150,000 AI credits. If a hard budget leaves no AI credits available, the scan cannot produce findings. Platform teams should therefore set budgets before enabling weekly scans across many repositories.

The scanner is not exhaustive. GitHub says the agent selects code for deeper analysis instead of reading every file in full, stops when its time budget is exhausted and can produce inaccurate findings. It may also duplicate a CodeQL alert. The crypto results are explicitly described as a starting point, not a complete cryptographic inventory or a compliance assessment.

That limitation matters for post-quantum work. A repository scan cannot see every managed service, load balancer, certificate authority, mobile client, hardware security module, third-party library or protocol endpoint that participates in a deployed system. It also cannot determine every retention period or trust lifetime that drives migration priority.

A practical rollout should begin with a small set of representative repositories rather than organization-wide weekly scanning. Run the scan, classify alerts into weak-now, migration-planning, test-only and false-positive groups, then measure how much review work each repository creates. This produces a baseline for both engineering capacity and AI-credit spending.

For each confirmed alert, record the asset, the cryptographic purpose, the owning team, the affected dependency or platform and the required compatibility window. A TLS library upgrade may be straightforward if both endpoints support the new configuration. A signing format used by firmware, offline verifiers or long-lived records may require a multi-year transition because every verifier must understand the replacement.

Engineers should also test closure behaviour. GitHub automatically closes an alert only when a fix changes the exact line that triggered it. A correct remediation elsewhere, such as a shared configuration update, may leave the alert open and require manual review. That is another reason not to use the backlog count as a direct security score.

The strongest use of the new preview is discovery and triage. It can expose cryptographic decisions that were previously hidden across application code and configuration, then place them in workflows teams already use. It should supplement a cryptographic inventory, architecture review and compliance process, not replace them.

https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/
