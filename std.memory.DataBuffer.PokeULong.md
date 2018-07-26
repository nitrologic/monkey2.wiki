_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeULong_
##### Method PokeULong:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.Ulong|ULong]] )
Writes a 64 bit unsigned long to the databuffer

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to write. |
