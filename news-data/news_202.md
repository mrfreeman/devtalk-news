Windmill released version 1.921.2 on December 26. The project's GitHub release notes describe a change to get_state in the Python client, which scripts use to read saved state from earlier runs. A server error, rejected token or failed connection now raises an exception instead of sending the script down the same path as a missing record. The updated wmill package is available on PyPI.

For failed reads, the client still returns None when the server responds with HTTP 404. The maintainers note that this can also happen when an existing resource refers to a variable or other resource that has been deleted.

A scheduled import illustrates the difference. If a job stores its last processed record as a checkpoint, a temporary read failure used to look like a first run and could send it back to the start of the dataset. Test the missing-checkpoint case and a server failure separately after upgrading. The first can initialize a checkpoint. The second should leave it alone and let the job's error handling decide whether to retry or alert.

https://github.com/windmill-labs/windmill/releases/tag/v1.921.2
