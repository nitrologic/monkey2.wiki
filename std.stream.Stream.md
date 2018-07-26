_[[std:|std]]:[[std.stream|std.stream]].Stream_
##### Class Stream Extends [[std:std.resource.Resource|Resource]]
Stream class.

| Aliases | |
|:---|:---|
| [[OpenFunc|OpenFunc]] | Stream open function type |

| Consts | |
|:---|:---|
| [[OpenFuncs|OpenFuncs]] | Stream open functions map |

| Properties | |
|:---|:---|
| [[ByteOrder|ByteOrder]] | The byte order of the stream. |
| [[Eof|Eof]] | True if no more data can be read from the stream. _(read only)_ |
| [[Length|Length]] | Current stream length. _(read only)_ |
| [[Position|Position]] | Current stream position. _(read only)_ |
| [[SharedPath|SharedPath]] |  _(read only)_ |

| Methods | |
|:---|:---|
| [[Close|Close]] | Closes the stream. |
| [[Read|Read]] | Reads data from the stream into memory. |
| [[ReadAll|ReadAll]] | Reads as many bytes as possible from a stream into memory. |
| [[ReadByte|ReadByte]] | Reads a byte from the stream. |
| [[ReadCString|ReadCString]] | Reads a null terminated cstring from the stream. |
| [[ReadDouble|ReadDouble]] | Reads a 64 bit double from the stream. |
| [[ReadFloat|ReadFloat]] | Reads a 32 bit float from the stream. |
| [[ReadInt|ReadInt]] | Reads a 32 bit int from the stream. |
| [[ReadLine|ReadLine]] | Reads a line of text from the stream. |
| [[ReadLong|ReadLong]] | Reads a 32 bit long from the stream. |
| [[ReadShort|ReadShort]] | Reads a 16 bit short from the stream. |
| [[ReadSizedString|ReadSizedString]] | Reads a size prefixed string from the stream. |
| [[ReadString|ReadString]] | Reads the entire stream into a string. |
| [[ReadUByte|ReadUByte]] | Reads an unsigned byte from the stream. |
| [[ReadUInt|ReadUInt]] | Reads a 32 bit unsigned int from the stream. |
| [[ReadULong|ReadULong]] | Reads a 32 bit unsigned long from the stream. |
| [[ReadUShort|ReadUShort]] | Reads a 16 bit unsigned short from the stream. |
| [[Reopen|Reopen]] | Reopens the stream. |
| [[Seek|Seek]] | Seeks to a position in the stream. |
| [[Skip|Skip]] | Reads data from the stream and throws it away. |
| [[Write|Write]] | Writes data to the stream from memory. |
| [[WriteByte|WriteByte]] | Writes a byte to the stream. |
| [[WriteCString|WriteCString]] | Writes a null terminated cstring to the stream. |
| [[WriteDouble|WriteDouble]] | Writes a 64 bit double to the stream. |
| [[WriteFloat|WriteFloat]] | Writes a 32 bit float to the stream, |
| [[WriteInt|WriteInt]] | Writes a 32 bit int to the stream. |
| [[WriteLine|WriteLine]] | Writes a line of text to the stream. |
| [[WriteLong|WriteLong]] | Writes a 64 bit long to the stream. |
| [[WriteShort|WriteShort]] | Writes a 16 bit short to the stream. |
| [[WriteSizedString|WriteSizedString]] | Writes a size prefixed string to the stream. |
| [[WriteString|WriteString]] | Writes a string to the stream (NOT null terminated). |
| [[WriteUByte|WriteUByte]] | Write an unsigned byte to the stream. |
| [[WriteUInt|WriteUInt]] | Writes a 32 bit unsigned int to the stream. |
| [[WriteULong|WriteULong]] | Writes a 64 bit unsigned long to the stream. |
| [[WriteUShort|WriteUShort]] | Writes a 16 bit unsigned short to the stream. |

| Functions | |
|:---|:---|
| [[Open|Open]] | Opens a stream |
