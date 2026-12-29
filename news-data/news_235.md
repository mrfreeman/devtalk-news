OpenSSH released 10.7 on December 28. The project's release notes say the client now calculates two of the tokens accepted by ControlPath differently. ControlPath tells SSH where to find the local socket for a shared connection. If a configuration uses one of the affected tokens, a client running 10.7 can look for a different socket from the one created by an older client.

This can change the behavior of deployment scripts that open several SSH sessions to the same host. A command may still succeed by establishing a fresh connection, which can add a handshake and trigger authentication again. On a staging runner, try two consecutive commands that normally share a connection. Confirm that the second command reuses the first connection, and repeat the check with the client versions that will coexist during the rollout.

The release is available from the OpenSSH mirrors. The maintainers say the portable build reports version 10.7p2 because of a packaging oversight. The 10.7p1 and 10.7p2 archives contain the same release, and both Git tags point to the same commit.

https://www.openbsd.org/openssh/releasenotes.html
