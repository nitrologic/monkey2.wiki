_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeLong_
##### Method PokeLong:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.Long|Long]] )
Writes a 64 bit long to the databuffer

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to write. |
