FastAPI 0.169.1 shipped on December 27 and is available on PyPI. The FastAPI release notes describe a change to Pydantic validation for individual request parameters. When a path, query, header, cookie or form parameter reaches validation as a string, FastAPI now uses Pydantic's string mode. The patch keeps Python-mode validation for query lists and query models.

This matters when an annotation accepts more than one type. With a path parameter that accepts either a UUID or a string, the project's regression tests show that UUID-shaped input reaches the handler as a UUID object, while other text still arrives as a string. The tests also show that a strict datetime path parameter accepts a full timestamp and returns HTTP 422 for a date without a time.

When upgrading an API that accepts both UUIDs and slugs, send both kinds of identifier to a real endpoint and assert which lookup runs. A test that checks only for HTTP 200 can miss a change in which record the handler looks up if both branches return successful responses. Include a UUID-shaped slug if your data model permits one.

https://github.com/fastapi/fastapi/releases/tag/0.169.1
