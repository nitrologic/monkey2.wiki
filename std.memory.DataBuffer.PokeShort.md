_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeShort_
##### Method PokeShort:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.Short|Short]] )
Writes a 16 bit short to the databuffer

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to write. |
