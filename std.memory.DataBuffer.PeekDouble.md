_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PeekDouble_
##### Method PeekDouble:[[monkey:monkey.types.Double|Double]]( offset:[[monkey:monkey.types.Int|Int]] )
Reads a 64 bit double from the databuffer.

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to read. |
