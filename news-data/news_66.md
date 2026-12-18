Imagine a deployment rule that allows previews only when a service carries the label preview=true. Your test suite has two services. One sets the label to true, the other to false. Both cases pass after an agent simplifies the rule. What happens to the older service that never had the label?

That third case is worth adding to a code review. Looking up an absent key can produce an evaluation error, and the application may handle an error differently from an explicit refusal.

On December 16, Google’s Common Expression Language team released CEL Skills, an open-source toolkit for coding agents working on rules like these. Its cel-expr command-line tool can compile an expression against the variables and functions the application actually exposes, run test cases and report which branches ran. Agents can also use those tools through an MCP server.

For a refactor, cel-verifier can check whether two expressions are equivalent. A useful review starts one step earlier. Write down what the service should do for each of the three inputs, then compare the old rule and its replacement. If the original mishandles the missing label, preserving its behavior would preserve the bug.

https://opensource.googleblog.com/2026/12/announcing-cel-skills-empowering-ai-agents-to-author-test-debug-and-optimize-cel-expressions.html
