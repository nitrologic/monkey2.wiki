_[[std:|std]]:[[std.stream|std.stream]].[[std.stream.Stream|Stream]].Read_
##### Method Read:[[monkey:monkey.types.Int|Int]]( buf:Void Ptr,count:[[monkey:monkey.types.Int|Int]] )
##### Method Read:[[monkey:monkey.types.Int|Int]]( data:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
Reads data from the stream into memory.

Reads `count` bytes of data from the stream into either a raw memory pointer or a databuffer.

Returns the number of bytes actually read.

| Parameters |    |
|:-----------|:---|
| `buf` | buf A pointer to the memory to read the data into. |
| `data` | data The databuffer to read the data into. |
| `count` | count The number of bytes to read from the stream. |
