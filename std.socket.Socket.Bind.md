_[[std:|std]]:[[std.socket|std.socket]].[[std.socket.Socket|Socket]].Bind_
##### Function Bind:[[std:std.socket.Socket|Socket]]( service:[[monkey:monkey.types.String|String]],flags:[[std:std.socket.SocketFlags|SocketFlags]]=SocketFlags.Passive )
##### Function Bind:[[std:std.socket.Socket|Socket]]( hostname:[[monkey:monkey.types.String|String]],service:[[monkey:monkey.types.String|String]] )
Creates a datagram server socket.

Returns a new datagram server socket bound to 'service' if successful.

`service` can also be an integer port number.

Returns null upon failure.
