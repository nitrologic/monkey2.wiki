_[[std:|std]]:[[std.socket|std.socket]].[[std.socket.SocketStream|SocketStream]].Read_
##### Method Read:[[monkey:monkey.types.Int|Int]]( buf:Void Ptr,count:[[monkey:monkey.types.Int|Int]] )
##### Method Read:[[monkey:monkey.types.Int|Int]]( data:[[std:std.memory.DataBuffer|DataBuffer]],offset:[[monkey:monkey.types.Int|Int]],count:[[monkey:monkey.types.Int|Int]] )
Reads data from the socket stream.

Reads at most `count` bytes from the socket.

Returns 0 if the socket has been closed by the peer.

Can return less than `count`, in which case you may have to read again if you know there's more data coming.

| Parameters |    |
|:-----------|:---|
| `buf` | buf The memory buffer to read data into. |
| `count` | count The number of bytes to read from the socket stream. |
