_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PeekFloat_
##### Method PeekFloat:[[monkey:monkey.types.Float|Float]]( offset:[[monkey:monkey.types.Int|Int]] )
Reads a 32 bit float from the databuffer.

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to read. |
