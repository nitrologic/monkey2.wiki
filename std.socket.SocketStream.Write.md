_[[std:|std]]:[[std.socket|std.socket]].[[std.socket.SocketStream|SocketStream]].Write_
##### Method Write:[[monkey:monkey.types.Int|Int]]( buf:Void Ptr,count:[[monkey:monkey.types.Int|Int]] )
##### Method Write:[[monkey:monkey.types.Int|Int]]( data:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
Writes data to the socket stream.

Writes `count` bytes to the socket.

Returns the number of bytes actually written.

Can return less than `count` if the socket has been closed by the peer or if an error occured.

| Parameters |    |
|:-----------|:---|
| `buf` | buf The memory buffer to write data from. |
| `count` | count The number of bytes to write to the socket stream. |
