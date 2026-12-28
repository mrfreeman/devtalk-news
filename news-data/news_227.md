AWS announced on December 28 that IoT Core can serve TLS certificates with ECDSA P-384 keys on customer-managed domains. To use the option, choose a P-384 certificate in AWS Certificate Manager when setting up the domain configuration. The change concerns the certificate the endpoint presents to devices. Devices that authenticate with client certificates continue to present their own credentials.

The AWS IoT Core Developer Guide says clients must send a Server Name Indication value that matches the configured hostname. AWS also advises checking P-384 support in device TLS libraries. Those checks matter most on older firmware, where a connection can fail during the TLS handshake before the device has a chance to publish any telemetry.

Before rotating a production endpoint, try a separate test hostname with devices running each supported firmware version. Check that they connect with certificate verification enabled and can publish a test message over MQTT. A successful connection from a desktop client tells you the endpoint is reachable. The fleet test tells you which firmware can actually use it.

https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iot-core-p384-custom-domain/
