_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeUInt_
##### Method PokeUInt:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.Uint|UInt]] )
Writes a 32 bit unsigned int to the databuffer

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to write. |
