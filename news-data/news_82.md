AWS published Security Bulletin 2026-233 on December 18 for two vulnerabilities in Deep Java Library, an open-source Java framework used to load and run machine-learning models. Both issues affect versions before 0.37.0. The fixed release changes model-loading defaults, so teams should treat the upgrade as both a security patch and a compatibility change.

CVE-2026-155221 concerns model packages that contain Java source files. Earlier DJL versions could compile bundled sources while loading a model. An attacker who controls the package could use that behavior to run arbitrary code inside the application process. DJL 0.37.0 disables compilation of bundled Java sources by default.

This boundary is easy to underestimate because a model artifact often looks like passive data. In practice, a package may include a translator or preprocessing logic under its classes directory. If the loader can compile that source, approving the model effectively approves code execution with the permissions, secrets and network access of the serving process.

CVE-2026-155222 is a server-side request forgery issue in remote URL loading. An attacker who controls the artifact URL could make the DJL process request a non-public destination directly or through a redirect. AWS specifically includes cloud instance metadata services in the risk. The attacker might also learn whether a destination is reachable, receive error text and obtain a digest of the response.

Version 0.37.0 restricts remote fetches to public HTTP and HTTPS destinations and follows redirects with a bounded hop count. Unrestricted remote loading remains available only through an explicit opt-in setting. Compilation of bundled Java sources can also be re-enabled explicitly, but doing so restores part of the old attack surface.

The safer defaults may break legitimate deployments. A service that pulls models from an internal mirror resolving to a private address will fail unless its architecture or configuration changes. A model that supplies its translator only as raw Java source will no longer compile automatically. Models with a precompiled class or JAR, and applications that provide the translator programmatically, are not affected by that compilation default.

The first action is to inventory every dependency path that brings in ai.djl:api, including BOMs, platform dependencies, model servers and internal distributions. Upgrade to 0.37.0 or later, then confirm the resolved runtime version in the built artifact rather than relying only on the version declared in a build file. Forks and derivative code need the corresponding fixes as well.

Teams should also review where model packages originate. Pin trusted artifacts by version and digest, keep their provenance with the deployment record, and reject packages that contain unexpected Java sources. A CI check for source files under model class directories can detect the risky layout before it reaches production. This is a practical control derived from the advisory, not a replacement for the upgrade.

If an immediate upgrade is impossible, AWS recommends loading only trusted packages and removing Java sources that the team did not author. Running on a JRE rather than a full JDK also prevents the compilation step because no system Java compiler is available, but AWS explicitly says these measures are not full substitutes for patching.

For the URL-loading issue, do not pass user-controlled or otherwise untrusted locations into DJL model or repository APIs. On EC2, require IMDSv2 so the simple metadata credential path is unavailable. Restrict outbound traffic to approved artifact hosts. A djl-serving management endpoint should not be exposed to untrusted networks; bind it locally or constrain access with security groups.

One limitation remains important after upgrading. AWS says file URLs passed to the model-loading API are still accepted because the caller is considered trusted. Applications that convert external input into model locations therefore still need their own scheme allowlist and path validation. The library update narrows remote network access, but it does not make an untrusted artifact locator safe by itself.

A useful verification plan has three parts. First, load known production models and confirm translators still initialize. Second, test an internal mirror and expected redirects so the new public-destination checks fail only where intended. Third, run negative tests with a package containing an unexpected Java source, a private-address URL and a redirect toward a metadata endpoint.

The broader engineering lesson is that model loading belongs in the software supply-chain threat model. Model files, translators, download locations and serving permissions form one execution path. DJL 0.37.0 closes dangerous defaults, but provenance checks, constrained networking and a low-privilege serving process remain necessary if a model source is compromised.

https://aws.amazon.com/security/security-bulletins/2026-233-aws/
