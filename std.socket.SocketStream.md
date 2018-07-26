_[[std:|std]]:[[std.socket|std.socket]].SocketStream_
##### Class SocketStream Extends [[std:std.stream.Stream|Stream]]
The SocketStream class.

A socket stream provides a 'wrapper' around a socket that lets you read and write the socket as if it was a stream.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new socketsteam from an existing socket. |

| Properties | |
|:---|:---|
| [[Eof|Eof]] | True if socket has been closed. _(read only)_ |
| [[Length|Length]] | Always -1. _(read only)_ |
| [[Position|Position]] | Always 0. _(read only)_ |
| [[Socket|Socket]] | The underlying socket. _(read only)_ |

| Methods | |
|:---|:---|
| [[OnClose|OnClose]] | Closes the socket. |
| [[Read|Read]] | Reads data from the socket stream. |
| [[Seek|Seek]] | No operation. |
| [[Write|Write]] | Writes data to the socket stream. |
