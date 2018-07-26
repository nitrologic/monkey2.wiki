_[[std:|std]]:[[std.socket|std.socket]].[[std.socket.Socket|Socket]].Send_
##### Method Send:[[monkey:monkey.types.Int|Int]]( data:Void Ptr,size:[[monkey:monkey.types.Int|Int]] )
Sends data on a connected socket.

Writes `size` bytes to the socket.

Returns the number of bytes actually written.

Can return less than `size` if the socket has been closed by the peer or if an error occured.

| Parameters |    |
|:-----------|:---|
| `buf` | buf The memory buffer to write data from. |
| `size` | size The number of bytes to write to the socket. |
