_[[std:|std]]:[[std.filesystem|std.filesystem]].StripDir_
##### Function StripDir:[[monkey:monkey.types.String|String]]( path:[[monkey:monkey.types.String|String]] )
Strips the directory component from a filesystem path.

If `path` is a root directory an empty string is returned.

If `path` does not contain a directory component, `path` is returned without modification.

| Parameters |    |
|:-----------|:---|
| `path` | path The filesystem path. |
