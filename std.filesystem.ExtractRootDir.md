_[[std:|std]]:[[std.filesystem|std.filesystem]].ExtractRootDir_
##### Function ExtractRootDir:[[monkey:monkey.types.String|String]]( path:[[monkey:monkey.types.String|String]] )
Extracts the root directory from a file system path.

A root directory is a directory path that:

* Starts with '//' or '/', or...

* Starts with 'blah:/', 'blah://' or 'blah::'.

| Parameters |    |
|:-----------|:---|
| `path` | path The filesystem path. |
