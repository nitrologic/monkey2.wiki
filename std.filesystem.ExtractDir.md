_[[std:|std]]:[[std.filesystem|std.filesystem]].ExtractDir_
##### Function ExtractDir:[[monkey:monkey.types.String|String]]( path:[[monkey:monkey.types.String|String]] )
Extracts the directory component from a filesystem path.

If `path` is a root directory it is returned without modification.

If `path` does not contain a directory component, an empty string is returned.

| Parameters |    |
|:-----------|:---|
| `path` | path The filesystem path. |
