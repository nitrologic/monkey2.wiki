_[[std:|std]]:[[std.filesystem|std.filesystem]].DeleteDir_
##### Function DeleteDir:[[monkey:monkey.types.Bool|Bool]]( dir:[[monkey:monkey.types.String|String]],recursive:[[monkey:monkey.types.Bool|Bool]]=false )
Deletes a directory at a filesystem path.

If `recursive` is true, all subdirectories are also deleted.

Returns true if successful.

| Parameters |    |
|:-----------|:---|
| `path` | path The filesystem path. |
| `recursive` | recursive True to delete subdirectories too. |
