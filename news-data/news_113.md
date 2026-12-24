Deno 2.9.10, released on December 22, changes what runs behind deno publish and deno pack. Deno's GitHub release notes say both commands now delegate to the JSR CLI. The runtime still performs its type checks and forwards the command options. The publish command sends a package to JSR, while the pack command produces an archive for npm consumers.

The implementation notes describe a new dependency for CI. By default, Deno looks up a compatible JSR CLI version through the npm registry and fetches the executable from its GitHub release if needed. If version lookup fails, Deno can fall back to a compatible binary it has already cached. A release job that pins only Deno can therefore pick up a different JSR CLI on a fresh runner. Teams that need reproducible releases can provision a fixed JSR CLI version and point Deno to it with JSR_BIN_PATH.

There is also a change inside the npm archive. The maintainers say the new output includes TypeScript source files and separate source maps, with declarations under the _dist directory. If your release job checks archive contents or assumes a declaration file lives next to the entry point, update that check after inspecting an archive from the new version.

A practical test is to pack one library on a clean runner, install the resulting archive in a separate Node.js project and exercise a public export. Run a TypeScript check there too. That catches missing files or broken declaration paths that tests against the source workspace can miss.

https://github.com/denoland/deno/releases/tag/v2.9.10
