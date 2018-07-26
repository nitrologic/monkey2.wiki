_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeDouble_
##### Method PokeDouble:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.Double|Double]] )
Writes a 64 bit double to the databuffer

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to write. |
