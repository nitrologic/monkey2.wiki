_[[std:|std]]:[[std.process|std.process]].ProcessStream_
##### Class ProcessStream Extends [[std:std.stream.Stream|Stream]]
The ProcessStream class.

| Properties | |
|:---|:---|
| [[Eof|Eof]] | True if process has ended. _(read only)_ |
| [[Length|Length]] | Always -1. _(read only)_ |
| [[Position|Position]] | Always 0. _(read only)_ |
| [[Process|Process]] | The underlying process. _(read only)_ |

| Methods | |
|:---|:---|
| [[Read|Read]] | Reads data from process stdout. |
| [[Seek|Seek]] | No operation. |
| [[Write|Write]] | Writes data to process stdin. |

| Functions | |
|:---|:---|
| [[Open|Open]] | Opens a process stream. |
