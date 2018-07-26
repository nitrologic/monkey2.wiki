_[[std:|std]]:[[std.stream|std.stream]].[[std.stream.Stream|Stream]].Seek_
##### Method Seek:Void( position:[[monkey:monkey.types.Int|Int]] )
Seeks to a position in the stream.

In debug builds, a runtime error will occur if the stream is not seekable or `position` is out of range.

| Parameters |    |
|:-----------|:---|
| `position` | position The position to seek to. |
