The Centrifugo project released version 5.9.0 of its JavaScript client on December 26. According to the project's GitHub release notes, the client can send a bigint as an exact JSON number without a configuration change. To preserve precision on receipt, enable the bigIntegers option. It returns integers that would lose precision as bigint and leaves the other numbers as number.

Both changes apply to the JSON protocol and need Chrome 114 or later, Firefox 135 or later, Safari 18.4 or later, or Node.js 21 or later. On older runtimes the receive option has no effect, and sending a bigint still throws a TypeError.

For an event stream that carries numeric record IDs, try replaying two events with adjacent IDs above JavaScript's safe integer range. Check that the client keeps two distinct records after decoding and after saving state. A client that uses JSON.stringify to save state needs to convert bigint values first. If you control the payload schema and need clients on several runtimes to agree on the ID type, a decimal string gives them one representation.

https://github.com/centrifugal/centrifuge-js/releases/tag/5.9.0
