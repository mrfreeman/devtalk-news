Moonshot AI released Kimi Code CLI 2.11.0 on December 23. The Kimi Code release notes add two ways to supply a prompt in non-interactive mode. Use kimi -p --stdin to read from a pipe until the input closes, or kimi -p --file followed by a path to load a UTF-8 text file. Both preserve line breaks. The CLI accepts one prompt source per invocation, including the existing option to pass the text inline.

A CI job could write a short instruction and a test failure summary to one file, then pass that file to the CLI. This moves multiline input out of shell arguments and gives the job a chance to redact the summary before sending it. Put the instruction in a versioned template so a change to the review criteria can be traced to a commit.

The command reference says blank input and unreadable files produce an error on standard error and a nonzero exit status before a model call. Check the step that produces the prompt too. A generator can fail after producing partial output, which means the CLI may still see a valid-looking prompt. A separate generation step with its own status check makes that failure easier to catch.

For a downstream parser, the CLI also supports stream-json output in non-interactive mode. Each line is a separate JSON object, and the stream can include tool events as well as replies. Test with a valid multiline prompt, an empty file and a failed generator before making the job a required check.

https://www.kimi.com/code/docs/en/kimi-code/whats-new.html
