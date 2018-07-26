_[[std:|std]]:[[std.stream|std.stream]].[[std.stream.Stream|Stream]].ReadAll_
##### Method ReadAll:[[monkey:monkey.types.Int|Int]]( buf:Void Ptr,count:[[monkey:monkey.types.Int|Int]] )
##### Method ReadAll:[[monkey:monkey.types.Int|Int]]( data:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
##### Method ReadAll:[[std:std.memory.DataBuffer|DataBuffer]]( count:[[monkey:monkey.types.Int|Int]] )
##### Method ReadAll:[[std:std.memory.DataBuffer|DataBuffer]](  )
Reads as many bytes as possible from a stream into memory.

Continously reads data from a stream until either `count` bytes are read or the end of stream is reached.

Returns the number of bytes read or the data read.

| Parameters |    |
|:-----------|:---|
| `buf` | buf memory to read bytes into. |
| `data` | data data buffer to read bytes into. |
| `count` | count number of bytes to read. |
