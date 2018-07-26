_[[std:|std]]:[[std.memory|std.memory]].DataBuffer_
##### Class DataBuffer Extends [[std:std.resource.Resource|Resource]]
DataBuffer class.

| Constructors | |
|:---|:---|
| [[New|New]] | Creates a new data buffer. |

| Properties | |
|:---|:---|
| [[ByteOrder|ByteOrder]] | The byte order of the databuffer. |
| [[Data|Data]] | A raw pointer to the databuffer's internal memory. _(read only)_ |
| [[Length|Length]] | The length of the databuffer in bytes. _(read only)_ |

| Methods | |
|:---|:---|
| [[Compress|Compress]] | Compresses data buffer. |
| [[CopyTo|CopyTo]] | Copies databuffer data to another databuffer. |
| [[Decompress|Decompress]] | Decompresses data buffer. |
| [[PeekByte|PeekByte]] | Reads a byte from the databuffer. |
| [[PeekCString|PeekCString]] | Reads a null terminated CString from the databuffer. |
| [[PeekDouble|PeekDouble]] | Reads a 64 bit double from the databuffer. |
| [[PeekFloat|PeekFloat]] | Reads a 32 bit float from the databuffer. |
| [[PeekInt|PeekInt]] | Reads a 32 bit int from the databuffer. |
| [[PeekLong|PeekLong]] | Reads a 64 bit long from the databuffer. |
| [[PeekShort|PeekShort]] | Reads a 16 bit short from the databuffer. |
| [[PeekString|PeekString]] | Reads a string from the databuffer. |
| [[PeekUByte|PeekUByte]] | Reads a ubyte from the databuffer. |
| [[PeekUInt|PeekUInt]] | Reads a 32 bit uint from the databuffer. |
| [[PeekULong|PeekULong]] | Reads a 64 bit ulong from the databuffer. |
| [[PeekUShort|PeekUShort]] | Reads a 16 bit ushort from the databuffer. |
| [[PokeByte|PokeByte]] | Writes a byte to the databuffer. |
| [[PokeCString|PokeCString]] | Writes a null terminated CString to the data buffer. |
| [[PokeDouble|PokeDouble]] | Writes a 64 bit double to the databuffer |
| [[PokeFloat|PokeFloat]] | Writes a 32 bit float to the databuffer |
| [[PokeInt|PokeInt]] | Writes a 32 bit int to the databuffer |
| [[PokeLong|PokeLong]] | Writes a 64 bit long to the databuffer |
| [[PokeShort|PokeShort]] | Writes a 16 bit short to the databuffer |
| [[PokeString|PokeString]] | Write a string to the databuffer. |
| [[PokeUByte|PokeUByte]] | Writes an unsigned byte to the databuffer. |
| [[PokeUInt|PokeUInt]] | Writes a 32 bit unsigned int to the databuffer |
| [[PokeULong|PokeULong]] | Writes a 64 bit unsigned long to the databuffer |
| [[PokeUShort|PokeUShort]] | Writes a 16 bit unsigned short to the databuffer |
| [[Resize|Resize]] | Resizes the databuffer. |
| [[Save|Save]] | Saves the contents of the databuffer to a file. |
| [[Slice|Slice]] | Creates a slice of the databuffer. |

| Functions | |
|:---|:---|
| [[Load|Load]] | Creates a databuffer with the contents of a file. |
