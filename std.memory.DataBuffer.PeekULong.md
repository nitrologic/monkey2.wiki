_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PeekULong_
##### Method PeekULong:[[monkey:monkey.types.Ulong|ULong]]( offset:[[monkey:monkey.types.Int|Int]] )
Reads a 64 bit ulong from the databuffer.

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to read. |
