_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeUShort_
##### Method PokeUShort:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.Ushort|UShort]] )
Writes a 16 bit unsigned short to the databuffer

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to write. |
