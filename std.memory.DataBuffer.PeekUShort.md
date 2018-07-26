_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PeekUShort_
##### Method PeekUShort:[[monkey:monkey.types.Ushort|UShort]]( offset:[[monkey:monkey.types.Int|Int]] )
Reads a 16 bit ushort from the databuffer.

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to read. |
