The Node.js project published version 27.0.0-alpha.0.6.0 on December 30. The Node.js release blog lists new support for the web File API. Starting Node with the --experimental-fileapi flag exposes FileReader, FileReaderSync and ProgressEvent. The download archive has binaries for Linux, macOS and Windows. The project designates the alpha builds for early testing.

FileReader takes a Blob or File and reports the result through events. For a file on disk, an application can create a Blob with fs.openAsBlob before passing it to the reader. The synchronous reader is available on the Node.js main thread with the flag enabled, while the web specification exposes it in dedicated and shared workers. Code that runs in both environments should account for that difference.

A library that handles uploads in a browser and in Node.js can add an optional CI job for the alpha build. Pass the same Blob containing non-ASCII text through both implementations and check the decoded text and the completion event. Keep the existing test job on a supported Node.js release to catch changes that would make the library depend on the experimental globals.

https://nodejs.org/en/blog/release/v27.0.0-alpha.0.6.0
