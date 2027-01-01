React Dropzone released version 21.0.0 on January 1. The project's GitHub release notes list a breaking change to the TypeScript signatures for onDrop, onDropAccepted, validator and getErrorMessage. These callbacks now declare their file inputs as FileWithPath. A handler that accepts the broader File type still compiles, and a handler that needs path or relativePath can now read those properties without a cast.

The upgrade can surface errors in a wrapper or unit test that calls one of these callbacks directly with a browser File. For example, a test may construct an image with the File constructor, then pass it to the dropzone validator. If the check only needs size or MIME type, keep that logic in a function that accepts File and test that function directly. Use a fixture with real path values when the test is meant to exercise directory handling.

The implementation notes describe a case where those properties can still be missing at runtime. A custom getFilesFromEvent can return plain File objects, leaving path and relativePath undefined. If your uploader uses a relative path to place files on the server, exercise both a normal folder drop and the custom input path before upgrading. Decide how the uploader handles a missing path before deriving a destination from it.

https://github.com/react-dropzone/react-dropzone/commit/145c2f28ecc2ab88611376998d24ca34b7bc1b36
