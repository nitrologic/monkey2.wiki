_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PeekString_
##### Method PeekString:[[monkey:monkey.types.String|String]]( offset:[[monkey:monkey.types.Int|Int]] )
##### Method PeekString:[[monkey:monkey.types.String|String]]( offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
Reads a string from the databuffer.

If `count` is omitted, all bytes from `offset` until the end of the data buffer are read.

| Parameters |    |
|:-----------|:---|
| `offset` | offset Byte offset to read the string. |
| `count` | count Number of bytes to read. |
