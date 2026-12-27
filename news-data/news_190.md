Postal Systems released PostalMime 4.3.1 on December 27. According to the project's GitHub release notes, version 4.3.0 could return an empty address when the sender's display name repeated the mailbox in single quotes. The patch restores the mailbox in that case. If the quoted text and mailbox contain different addresses, the address field still comes back empty.

The release also changes how the library handles long addresses containing non-ASCII characters. Postal Systems says parsing time now grows linearly with input length. The maintainers recommend the patch for 4.3.0 users and say earlier releases were unaffected by these two regressions.

For an inbound support system, a missing parsed address can send a valid reply to the manual triage queue. After updating the dependency, replay a redacted message from that queue in staging and check the parsed sender and the ticket it lands on. An application can acknowledge receipt successfully even when its routing step cannot resolve the sender.

https://github.com/postalsys/postal-mime/releases/tag/v4.3.1
