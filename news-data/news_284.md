Redocly released Redoc 3.5.0 on December 30. The open-source API reference renderer can now show media types and headers alongside individual multipart fields in OpenAPI body schemas. Its GitHub release notes also say that generated samples use the selected media type for each part. The update is available as version 3.5.0 of the redoc package on npm.

An upload endpoint can accept an image and a JSON object in the same request. The outer request is multipart, but the image part might be image/png while the metadata part is application/json. Putting those details next to the fields makes it easier to see why a client that sends the JSON as a plain string could be rejected. The release also fixes a sample generator bug that ignored a filename set in a part's Content-Disposition header.

For an API team upgrading its reference site, a useful test is to render one real upload operation where the OpenAPI definition specifies the encoding for each field. Compare the generated sample with a request already covered by an integration test. Check the media type and filename for the file part and the serialization of the metadata. That comparison can expose a gap between the contract and the example before an SDK author copies it.

https://github.com/Redocly/redoc/releases/tag/redoc%403.5.0
