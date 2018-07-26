_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PeekShort_
##### Method PeekShort:[[monkey:monkey.types.Short|Short]]( offset:[[monkey:monkey.types.Int|Int]] )
Reads a 16 bit short from the databuffer.

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to read. |
