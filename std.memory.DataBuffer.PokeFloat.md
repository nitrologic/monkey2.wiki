_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeFloat_
##### Method PokeFloat:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.Float|Float]] )
Writes a 32 bit float to the databuffer

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to write. |
