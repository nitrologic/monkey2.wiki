_[[std:|std]]:[[std.process|std.process]].[[std.process.ProcessStream|ProcessStream]].Read_
##### Method Read:[[monkey:monkey.types.Int|Int]]( buf:Void Ptr,count:[[monkey:monkey.types.Int|Int]] )
##### Method Read:[[monkey:monkey.types.Int|Int]]( data:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
Reads data from process stdout.

Reads at most `count` bytes from the process.

Returns 0 if the process has ended.

Can return less than `count`, in which case you may have to read again if you know there's more data coming.

| Parameters |    |
|:-----------|:---|
| `buf` | buf The memory buffer to read data into. |
| `count` | count The number of bytes to read from the process. |
