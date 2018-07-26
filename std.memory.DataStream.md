_[[std:|std]]:[[std.memory|std.memory]].DataStream_
##### Class DataStream Extends [[std:std.stream.Stream|Stream]]
DataStream class.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new datastream. |

| Properties | |
|:---|:---|
| [[Eof|Eof]] | True if no more data can be read from or written to the stream. _(read only)_ |
| [[Length|Length]] | Current datastream length. _(read only)_ |
| [[Position|Position]] | Current datastream position. _(read only)_ |

| Methods | |
|:---|:---|
| [[OnClose|OnClose]] | Closes the datastream. |
| [[Read|Read]] | Reads data from the datastream. |
| [[Seek|Seek]] | Seeks to a position in the datastream. |
| [[Write|Write]] | Writes data to the datastream. |

| Functions | |
|:---|:---|
| [[Open|Open]] | Opens a data stream. |
