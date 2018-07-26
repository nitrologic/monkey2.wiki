_[[std:|std]]:[[std.filesystem|std.filesystem]].CreateDir_
##### Function CreateDir:[[monkey:monkey.types.Bool|Bool]]( dir:[[monkey:monkey.types.String|String]],recursive:[[monkey:monkey.types.Bool|Bool]]=true,clean:[[monkey:monkey.types.Bool|Bool]]=false )
Creates a directory at a filesystem path.

| Parameters |    |
|:-----------|:---|
| `path` | path The filesystem path of the directory to create. |
| `recursive` | recursive If true, any required parent directories are also created. |
| `clean` | clean If true, any existing directory at `dir` is first deleted. |
