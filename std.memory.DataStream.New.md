_[[std:|std]]:[[std.memory|std.memory]].[[std.memory.DataStream|DataStream]].New_
##### Method New:Void( buf:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]]=0 )
##### Method New:Void( buf:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
Creates a new datastream.

A datastream wraps a databuffer so it can be used as if it were a stream.

In debug mode, a RuntimeError will occur if `offset` or `count` are outside the range of the databuffer.

| Parameters |    |
|:-----------|:---|
| `data` | data The databuffer to wrap. |
| `offset` | offset The starting offset. |
| `count` | count The number of bytes. |
