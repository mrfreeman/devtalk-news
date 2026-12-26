Glide published quicktype 27.0.0 on GitHub on December 26. The npm publishing workflow for the release completed successfully. The generator now preserves separate model types when a schema uses a field with a fixed value to identify each variant. Rust output can represent them as a tagged enum. Objective-C and Smithy still get a merged object.

Consider a job API that returns either a queued event with a queue position or a completed event with a result identifier. A single generated model with both fields optional leaves callers to check which fields apply. With a variant per event, a Rust consumer can match on the enum and access only the fields for that case. Existing callers that access fields on the old flat object may need to change even though the JSON payload is the same.

Review the generated diff and run decoding tests with a payload for each variant before updating a client SDK. The GitHub release notes also flag a separate check for teams that generate models from TypeScript. The new parser rejects conditional types, ReturnType and inline import expressions in type positions, so run generation itself in CI before compiling its output.

https://github.com/glideapps/quicktype/releases/tag/v27.0.0
