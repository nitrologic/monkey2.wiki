_[[mojo:|mojo]]:[[mojo.graphics|mojo.graphics]].[[mojo.graphics.Image|Image]].New_
##### Method New:Void( pixmap:[[std:std.graphics.Pixmap|std.graphics.Pixmap]],textureFlags:[[mojo:mojo.graphics.TextureFlags|TextureFlags]]=TextureFlags.FilterMipmap,shader:[[mojo:mojo.graphics.Shader|Shader]]=Null )
##### Method New:Void( texture:[[mojo:mojo.graphics.Texture|Texture]],rect:[[std:std.geom.Recti|std.geom.Recti]],shader:[[mojo:mojo.graphics.Shader|Shader]]=Null )
##### Method New:Void( texture:[[mojo:mojo.graphics.Texture|Texture]],shader:[[mojo:mojo.graphics.Shader|Shader]]=Null )
##### Method New:Void( atlas:[[mojo:mojo.graphics.Image|Image]],x:[[monkey:monkey.types.Int|Int]],y:[[monkey:monkey.types.Int|Int]],width:[[monkey:monkey.types.Int|Int]],height:[[monkey:monkey.types.Int|Int]] )
##### Method New:Void( atlas:[[mojo:mojo.graphics.Image|Image]],rect:[[std:std.geom.Recti|std.geom.Recti]] )
##### Method New:Void( width:[[monkey:monkey.types.Int|Int]],height:[[monkey:monkey.types.Int|Int]],format:[[std:std.graphics.PixelFormat|std.graphics.PixelFormat]],textureFlags:[[mojo:mojo.graphics.TextureFlags|TextureFlags]]=TextureFlags.FilterMipmap,shader:[[mojo:mojo.graphics.Shader|Shader]]=Null )
##### Method New:Void( width:[[monkey:monkey.types.Int|Int]],height:[[monkey:monkey.types.Int|Int]],textureFlags:[[mojo:mojo.graphics.TextureFlags|TextureFlags]]=TextureFlags.FilterMipmap,shader:[[mojo:mojo.graphics.Shader|Shader]]=Null )
Creates a new Image.

New( pixmap,... ) Creates an image from an existing pixmap.

New( texture,... ) Creates an image from an existing texture.

New( atlas,... ) Creates an image 'frame' from an 'atlas' image. The new images shares the same material as the atlas.

New( width,height,... ) Creates an image that can be rendered to using a canvas.

| Parameters |    |
|:-----------|:---|
| `pixmap` | pixmap Source image. |
| `texture` | texture Source texture. |
| `textureFlags` | textureFlags Image texture flags. |
| `shader` | shader Image shader. |
| `atlas` | atlas Source atlas image. |
| `rect` | rect Source rect. |
| `x,y,width,height` | x,y,width,height Source rect |
| `width,height` | width,height Image size. |
