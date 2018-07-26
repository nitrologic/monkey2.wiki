_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataBuffer|DataBuffer]].PokeString_
##### Method PokeString:Void( offset:[[monkey:monkey.types.Int|Int]],value:[[monkey:monkey.types.String|String]] )
Write a string to the databuffer.

If there is not enough room in the data buffer, the string data is truncated.

The string is written in utf8 format, but no null terminator is written. Use [[PokeCString]] to write a null terminated string.

| Parameters |    |
|:-----------|:---|
| `offset` | offset Byte offset to write the string. |
| `value` | value The string to write. |
