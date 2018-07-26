_[[std:|std]]:[[std.socket|std.socket]].Socket_
##### Class Socket Extends [[std:std.resource.Resource|Resource]]
The Socket class.

The socket class provides a thin wrapper around native Winsock and BSD sockets.

Sockets support asynchronous programming through the use of fibers. To connect, send or receive asynchronously, simply run the relevant socket code on its own fiber. Control will be returned to the 'main' gui fiber will the operation is busy.

Sockets are ipv4/ipv6 compatible.

| Properties | |
|:---|:---|
| [[Address|Address]] | The address of the socket. _(read only)_ |
| [[CanReceive|CanReceive]] | The number of bytes that can be received from the socket without blocking. _(read only)_ |
| [[Closed|Closed]] | True if socket has been closed. _(read only)_ |
| [[Connected|Connected]] | True if socket is connected to peer. _(read only)_ |
| [[PeerAddress|PeerAddress]] | The address of the socket peer. _(read only)_ |

| Methods | |
|:---|:---|
| [[Accept|Accept]] | Accepts a new incoming connection on a listening socket. |
| [[Close|Close]] | Closes a socket. |
| [[GetOption|GetOption]] | Gets a socket option. |
| [[Receive|Receive]] | Receives data on a connected socket. |
| [[ReceiveFrom|ReceiveFrom]] |  |
| [[Send|Send]] | Sends data on a connected socket. |
| [[SendTo|SendTo]] |  |
| [[SetOption|SetOption]] | Sets a socket option. |

| Functions | |
|:---|:---|
| [[Bind|Bind]] | Creates a datagram server socket. |
| [[Connect|Connect]] | Creates a connected socket. |
| [[Listen|Listen]] | Creates a stream server socket and listens on it. |
