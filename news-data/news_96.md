Microsoft published Visual Studio Code 1.151.1 on December 19 as a stable patch release. The release tag points to commit 5333c1d, and the VS Code project links that commit to a backport for CVE-2026-143945 in the V8 JavaScript engine.

The underlying flaw is a use-after-free in V8's JSON parser. The CVE record describes memory corruption after certain deeply nested malformed inputs cause JSON.parse to exit through an error path without unwinding internal state correctly. A SyntaxError is still thrown, but catching it does not repair the corrupted process state.

The OpenJS Foundation, which assigned the CVE, gives the issue a CVSS 3.0 score of 9.8 and classifies it as critical. Its published impact analysis is for Node.js 26, where an unauthenticated remote attacker who can supply JSON to an application may crash the process and, in a demonstrated case, execute code.

VS Code's public tracker is more limited in scope. It records the work as a backport for the same CVE, assigns it to the 1.151.1 milestone and references the V8 fix. The final 1.151.1 commit updates the bundled distribution build. Microsoft does not publish a separate VS Code exploit scenario or claim that the Node.js network attack path applies unchanged to the editor.

That distinction matters. The confirmed fact is that Microsoft shipped the relevant V8 correction in VS Code 1.151.1. Treating every VS Code installation as remotely exploitable through the Node.js example would go beyond the available evidence. The practical conclusion is still straightforward: desktop clients should move from 1.151.0 to 1.151.1 rather than trying to judge whether a particular extension or workspace can reach the vulnerable parser behavior.

For individual developers, first check Help and About and confirm the version is 1.151.1. Automatic updates may already have downloaded the patch, but a restart can be required to activate the new build. Managed fleets should query the installed application version instead of assuming that an update channel completed successfully.

The patch is available through the normal VS Code distribution channels for supported Windows, macOS and Linux systems. Package-manager mirrors can lag behind the upstream tag, so teams that deploy from an internal repository should verify both the version number and the source artifact before declaring the rollout complete.

There is an important platform limit. VS Code 1.151 no longer supports macOS Ventura 13 or macOS Sonoma 14. Microsoft says version 1.150 is the last available release for those systems and will not receive later product or security fixes. A Mac that remains on either operating system cannot solve this update by staying on 1.150 indefinitely.

The same applies to 32-bit ARM Linux. VS Code 1.150 is the final desktop release for armhf and no longer receives product updates or security fixes. Teams using older development boards, kiosks or lab machines need to move to a 64-bit ARM operating system, use a supported web client where appropriate or remove those devices from workflows that open untrusted code.

Engineering organizations should inventory more than employee laptops. Build images, remote development hosts, classroom machines, shared jump boxes and ephemeral workstations can preserve an old editor for months. A version policy should cover those assets and record exceptions with an operating-system migration date.

Extensions also deserve attention, but they are not a substitute for updating the host. Disabling an extension that processes JSON may reduce one suspected path while leaving other parser entry points available. Conversely, an extension crash after malformed data is not proof that this CVE was exploited. Patch first, then investigate telemetry and crash reports using normal incident procedures.

A useful rollout sequence is to update a small set of representative machines, restart the editor, reopen normal workspaces and run extension-host and remote-development smoke tests. Check terminals, debuggers, language servers, Dev Containers and authentication flows. Then expand the deployment and use version reporting to find machines that did not advance.

Teams with strict software supply-chain controls can pin the 1.151.1 release tag and verify the signed GitHub commit referenced by Microsoft. They should avoid redistributing an unofficial binary merely because it carries the same version string. The release repository provides the authoritative tag, commit and publication time.

This patch also illustrates why application inventories should include embedded runtimes. A vulnerability announced for V8 or Node.js can require updates in desktop applications that bundle related engine code even when those applications are not deployed as servers. Dependency scanners that only inspect project lockfiles will not necessarily find an outdated editor installation.

The primary source for the shipped version is Microsoft's Visual Studio Code GitHub release for 1.151.1. The linked project issue and merged backport establish the connection to CVE-2026-143945. The safest operational response is to confirm 1.151.1 on every supported desktop and create an explicit migration plan for systems that cannot install the 1.151 line.

https://github.com/microsoft/vscode/releases/tag/1.151.1
