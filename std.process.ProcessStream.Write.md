_[[std:|std]]:[[std.process|std.process]].[[std.process.ProcessStream|ProcessStream]].Write_
##### Method Write:[[monkey:monkey.types.Int|Int]]( buf:Void Ptr,count:[[monkey:monkey.types.Int|Int]] )
##### Method Write:[[monkey:monkey.types.Int|Int]]( data:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
Writes data to process stdin.

Writes `count` bytes to the process.

Returns the number of bytes actually written.

Can return less than `count` if the process has ended.

| Parameters |    |
|:-----------|:---|
| `buf` | buf The memory buffer to read data from. |
| `count` | count The number of bytes to write to the process. |
