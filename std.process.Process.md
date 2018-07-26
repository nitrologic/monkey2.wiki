_[[std:|std]]:[[std.process|std.process]].Process_
##### Class Process

| Fields | |
|:---|:---|
| [[Finished|Finished]] | Invoked when process has finished executing. |
| [[StderrReady|StderrReady]] | Invoked when proces has written to stderr (TODO). |
| [[StdoutReady|StdoutReady]] | Invoked when process has written to stdout. |

| Properties | |
|:---|:---|
| [[ExitCode|ExitCode]] | Process exit code. _(read only)_ |
| [[StderrAvail|StderrAvail]] | Process stder bytes available to read (TODO). _(read only)_ |
| [[StdoutAvail|StdoutAvail]] | Process stdout bytes available to read. _(read only)_ |

| Methods | |
|:---|:---|
| [[ReadStderr|ReadStderr]] | Read process stderr (TODO). |
| [[ReadStdout|ReadStdout]] | Read process stdout. |
| [[SendBreak|SendBreak]] | Send break signal to process. |
| [[Start|Start]] | Starts a new process. |
| [[Terminate|Terminate]] | Terminate process. |
| [[WriteStdin|WriteStdin]] | Write process stdin. |
