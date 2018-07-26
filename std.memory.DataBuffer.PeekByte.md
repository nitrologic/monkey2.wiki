_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PeekByte_
##### Method PeekByte:[[monkey:monkey.types.Byte|Byte]]( offset:[[monkey:monkey.types.Int|Int]] )
Reads a byte from the databuffer.

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to read. |
