_[[std:|std]]:[[std.socket|std.socket]].[[std.socket.Socket|Socket]].Receive_
##### Method Receive:[[monkey:monkey.types.Int|Int]]( data:Void Ptr,size:[[monkey:monkey.types.Int|Int]] )
Receives data on a connected socket.

Reads at most `size` bytes from the socket.

Returns 0 if the socket has been closed by the peer.

Can return less than `size`, in which case you may have to read again if you know there's more data coming.

| Parameters |    |
|:-----------|:---|
| `buf` | buf The memory buffer to read data into. |
| `size` | size The number of bytes to read from the socket. |
