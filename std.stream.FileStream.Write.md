_[[std:|std]]:[[std.stream|std.stream]].[[std.stream.FileStream|FileStream]].Write_
##### Method Write:[[monkey:monkey.types.Int|Int]]( buf:Void Ptr,count:[[monkey:monkey.types.Int|Int]] )
##### Method Write:[[monkey:monkey.types.Int|Int]]( data:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
Writes data to the filestream.

Writing past the end of the file will increase the length of a filestream.

| Parameters |    |
|:-----------|:---|
| `buf` | buf A pointer to the memory to write the data from. |
| `count` | count The number of bytes to write. |
