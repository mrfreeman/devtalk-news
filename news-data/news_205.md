The urfave/cli project published version 3.17.1 on December 27. According to the project's GitHub release notes, the patch fixes shell completion for Go programs that use ReadArgsFromStdin. Completion requests and the command that generates completion scripts now skip the step that reads arguments from standard input. Previously, a request could wait for input from the terminal while the user was trying to complete a command or load a completion script.

The release also changes what happens in a regular run when standard input carries both arguments and data. For an action that reads from the command's Reader, the library now preserves data it buffered after the double-hyphen argument terminator. This matters when a pipeline sends a short argument header followed by records that the action processes.

For maintainers, these paths deserve separate regression checks. Run completion in a pseudo-terminal with a timeout to catch a blocked prompt. In a separate pipeline test, send arguments followed by the terminator and a known payload, then assert that the action reads the expected bytes. A test that only checks the parsed arguments can pass even when the action loses part of its input.

https://github.com/urfave/cli/releases/tag/v3.17.1
