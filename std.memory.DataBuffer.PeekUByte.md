_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PeekUByte_
##### Method PeekUByte:[[monkey:monkey.types.Ubyte|UByte]]( offset:[[monkey:monkey.types.Int|Int]] )
Reads a ubyte from the databuffer.

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to read. |
