_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PeekUInt_
##### Method PeekUInt:[[monkey:monkey.types.Uint|UInt]]( offset:[[monkey:monkey.types.Int|Int]] )
Reads a 32 bit uint from the databuffer.

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to read. |
