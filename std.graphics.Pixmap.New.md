_[[std:|std]]:[[std.graphics|std.graphics]].[[std.graphics.Pixmap|Pixmap]].New_
##### Method New:Void( width:[[monkey:monkey.types.Int|Int]],height:[[monkey:monkey.types.Int|Int]],format:[[std:std.graphics.PixelFormat|PixelFormat]]=PixelFormat.RGBA8 )
##### Method New:Void( width:[[monkey:monkey.types.Int|Int]],height:[[monkey:monkey.types.Int|Int]],format:[[std:std.graphics.PixelFormat|PixelFormat]],data:[[monkey:monkey.types.Ubyte|UByte]] Ptr,pitch:[[monkey:monkey.types.Int|Int]] )
Creates a new pixmap.

When you have finished with the pixmap, you should call its inherited [[resource.Resource.Discard]] method.

| Parameters |    |
|:-----------|:---|
| `width` | width The width of the pixmap in pixels. |
| `height` | height The height of the pixmap in pixels. |
| `format` | format The pixmap format. |
| `data` | data A pointer to the pixmap data. |
| `pitch` | pitch The pitch of the data. |
