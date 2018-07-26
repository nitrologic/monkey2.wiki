_[[std:|std]]:[[std.socket|std.socket]].[[std.socket.Socket|Socket]].Listen_
##### Function Listen:[[std:std.socket.Socket|Socket]]( service:[[monkey:monkey.types.String|String]],backlog:[[monkey:monkey.types.Int|Int]]=32,flags:[[std:std.socket.SocketFlags|SocketFlags]]=SocketFlags.Passive )
##### Function Listen:[[std:std.socket.Socket|Socket]]( hostname:[[monkey:monkey.types.String|String]],service:[[monkey:monkey.types.String|String]],backlog:[[monkey:monkey.types.Int|Int]]=128 )
Creates a stream server socket and listens on it.

Returns a new stream server socket listening at `service` if successful.

`service` can also be an integer port number.

Returns null upon failure.
