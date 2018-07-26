_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeInt_
##### Method PokeInt:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.Int|Int]] )
Writes a 32 bit int to the databuffer

In debug builds, a runtime error will occur if `offset` is outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `offset` | offset The offset to write. |
