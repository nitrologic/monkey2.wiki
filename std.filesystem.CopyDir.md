_[[std:|std]]:[[std.filesystem|std.filesystem]].CopyDir_
##### Function CopyDir:[[monkey:monkey.types.Bool|Bool]]( srcDir:[[monkey:monkey.types.String|String]],dstDir:[[monkey:monkey.types.String|String]],recursive:[[monkey:monkey.types.Bool|Bool]]=true )
Copies a directory.

Copies a directory from `srcDir` to `dstDir`.

If `recursive` is true, all subdirectories are also copied.

Returns true if successful.

| Parameters |    |
|:-----------|:---|
| `srcDir` | srcDir Source directory. |
| `dstDir` | dstDir Destination directory. |
| `recursive` | recursive Recursive flag. |
