The Nodemailer project released version 11.3.0 on December 26. The GitHub release notes introduce unsubscribePost in the list option for messages. It adds the List-Unsubscribe-Post header for RFC 8058 one-click unsubscribe. A working setup also needs an HTTPS endpoint that processes the unsubscribe POST and a DKIM signature that covers both unsubscribe headers.

The upgrade also changes how existing list settings turn into message headers. If you provide a web address and a mailto address, the library now puts both in a single List-Unsubscribe header. When the list option and the custom headers contain the same list header, the value from list takes precedence.

For a service that sends a newsletter through an SMTP relay, send a staging message through the same relay and signing setup used in production. Inspect the received message to check that the web and email options both survived in one header, then exercise the POST endpoint with a test subscriber. This checks the delivered message and the application behavior that the new option depends on.

https://github.com/nodemailer/nodemailer/releases/tag/v11.3.0
