_[[std:|std]]:[[std.socket|std.socket]].SocketAddress_
##### Class SocketAddress
The SocketAddress class.

A socket address encapsulates the hostname and service of a socket.

Socket address objects are returned by the [[Socket.Address]] and [[Socket.PeerAddress]] properties, and indirectly returned by [[Socket.ReceiveFrom]].

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new empty socket address. |

| Properties | |
|:---|:---|
| [[Host|Host]] | The hostname represented by the address. _(read only)_ |
| [[Service|Service]] | The service represented by the address. _(read only)_ |

| Methods | |
|:---|:---|
| [[OpCmp|Operator <=>]] | Comparison operator. |
| [[To|To]] | Converts the address to a string. |
