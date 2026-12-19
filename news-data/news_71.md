The Node.js Project published a critical security advisory on December 17 for CVE-2026-143945, a memory corruption flaw in the JSON parser bundled with Node.js 26. A remote unauthenticated attacker who can submit JSON to an affected application can crash the process and may be able to execute code on the server. The fix is available in Node.js 26.15.1.

The bug sits in V8 14.6. Certain deeply nested and malformed documents leave the parser in an inconsistent state when JSON.parse rejects them. Although the application receives the expected SyntaxError, process memory has already been corrupted. Catching the exception does not restore safety, and framework body parsers do not create a protection boundary because they eventually reach the same runtime parser.

Every Node.js 26 release through 26.15.0 is affected. Node.js 27 alpha builds through 27.0.0-alpha.0.3.0 are also affected, with the fix in alpha.0.4.0. Node.js 22 and 24 use older V8 versions that do not contain this vulnerable code, so the project says those release lines need no action for this issue.

The security team reproduced remote code execution against an official Node.js 26.15.0 binary and a minimal HTTP application. The reported exploit required a specific binary, an endpoint that returned attacker-controlled parsed data, and a direct connection without nginx. Those conditions only describe the demonstrated exploit. They are not a safe filter for deciding which systems can wait: other layouts can still be crashed, and another exploit may use different conditions.

The operational priority is therefore inventory, replacement and restart. Teams should locate Node.js 26 in production containers, serverless runtimes, build images and developer toolchains, upgrade to 26.15.1 or later, rebuild images without relying on a cached base layer, and restart every long-running process. Checking a repository manifest alone is insufficient because the actual runtime can come from an image tag, platform image or host installation.

After deployment, verify the version from inside the running workload and confirm that all replicas were replaced. Canary the update where availability requirements demand it, but do not use input depth limits, exception handling or a reverse proxy as a substitute for patching. Those controls may reduce exposure to one known exploit shape, yet they do not repair corrupted parser state.

A useful follow-up is to add runtime versions to deployment inventory and software bills of materials, then alert when a production image resolves to a vulnerable interpreter. This incident is a reminder that built-in language functions inherit the security properties of the engine beneath them. Application code can call a familiar standard API correctly and still be exposed through the exact runtime binary that executes it.

https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability
