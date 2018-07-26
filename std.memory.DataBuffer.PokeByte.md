_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeByte_
##### Method PokeByte:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.Byte|Byte]] )
Writes a byte to the databuffer.

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to write. |
