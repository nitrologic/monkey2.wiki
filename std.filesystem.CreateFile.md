_[[std:|std]]:[[std.filesystem|std.filesystem]].CreateFile_
##### Function CreateFile:[[monkey:monkey.types.Bool|Bool]]( path:[[monkey:monkey.types.String|String]],createDir:[[monkey:monkey.types.Bool|Bool]]=true )
Creates a file at a filesystem path.

Any existing file at the path will be overwritten.

Returns true if successful.

| Parameters |    |
|:-----------|:---|
| `path` | path The filesystem path of the file file to create. |
| `createDir` | createDir If true, also creates the file directory if necessary. |
