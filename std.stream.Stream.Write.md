_[[std:|std]]:[[std.stream|std.stream]].[[std.stream.Stream|Stream]].Write_
##### Method Write:[[monkey:monkey.types.Int|Int]]( buf:Void Ptr,count:[[monkey:monkey.types.Int|Int]] )
##### Method Write:[[monkey:monkey.types.Int|Int]]( data:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
Writes data to the stream from memory.

Writes `count` bytes of data to the stream from either a raw memory pointer or a databuffer.

Returns the number of bytes actually written

| Parameters |    |
|:-----------|:---|
| `buf` | buf A pointer to the memory to write the data from. |
| `data` | data The databuffer to write the data from. |
| `count` | count The number of bytes to write to the stream. |
