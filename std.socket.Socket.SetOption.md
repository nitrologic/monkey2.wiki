_[[std:|std]]:[[std.socket|std.socket]].[[std.socket.Socket|Socket]].SetOption_
##### Method SetOption:Void( opt:[[monkey:monkey.types.String|String]],value:[[monkey:monkey.types.Int|Int]] )
Sets a socket option.

Currently, only "TCP_NODELAY" is supported, which should be 1 to enable, 0 to disable.
