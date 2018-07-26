_[[std:|std]]:[[std.stream|std.stream]].[[std.stream.FileStream|FileStream]].Open_
##### Function Open:[[std:std.stream.FileStream|FileStream]]( path:[[monkey:monkey.types.String|String]],mode:[[monkey:monkey.types.String|String]] )
Opens a file and returns a new filestream.

When opening a file using "r" or "rw", the file must already exist or the function will fail and null will be returned.

When opening a file using "w", any existing file at the same path will be overwritten.

| Parameters |    |
|:-----------|:---|
| `path` | path The path of the file to open. |
| `mode` | mode The mode to open the file in: "r", "w" or "rw". |
